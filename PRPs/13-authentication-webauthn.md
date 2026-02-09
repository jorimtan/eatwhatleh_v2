# PRP-13: WebAuthn Passwordless Authentication

## Feature Overview

WebAuthn Passwordless Authentication provides secure, convenient user authentication using biometric authenticators (fingerprint, Face ID, Windows Hello) or security keys instead of traditional passwords. This modern authentication flow leverages the WebAuthn/FIDO2 standard with @simplewebauthn libraries, JWT session management (7-day expiry, HTTP-only cookies), and route protection via proxy.ts (Next.js 16).

**Key Capabilities:**
- Passwordless registration (biometric or security key)
- Biometric login (Touch ID, Face ID, fingerprint, Windows Hello)
- JWT session management (7-day expiry, secure HTTP-only cookies)
- Route protection via proxy.ts (excludes `/auth/*` and public assets)
- User data isolation (each user sees only their data)
- Multiple authenticator support per user
- WebAuthn credential management
- Secure session refresh

**Security Benefits:**
- No password storage (eliminates credential stuffing)
- Phishing-resistant (domain-bound credentials)
- No password reuse across sites
- Biometric data never leaves device
- FIDO2/WebAuthn industry standard

## User Stories

### Primary Users
1. **New User** - First-time visitor wanting to create account
2. **Returning User** - Existing user logging back in
3. **Security-Conscious User** - User prioritizing account security
4. **Multi-Device User** - User accessing from multiple devices

### User Stories

**As a new user**, I want to:
- Register without creating password
- Use my fingerprint/Face ID
- Complete registration in <30 seconds
- Trust the security of my data
- Not worry about password strength

**As a returning user**, I want to:
- Log in with single tap (Touch ID)
- No password to remember
- Fast login (<5 seconds)
- Session remembered for 7 days
- Easy re-authentication when expired

**As a security-conscious user**, I want to:
- Use hardware-backed credentials
- Know my biometric data stays on device
- Trust WebAuthn industry standard
- See what authenticators I've registered
- Remove old authenticators

**As a multi-device user**, I want to:
- Register multiple authenticators
- Use iPhone for mobile, MacBook for desktop
- Separate credentials per device
- Manage all authenticators
- Revoke lost device access

## User Flow

### First-Time Registration (iOS Safari)

```
1. User visits eatwhatleh.app on iPhone
2. Redirected to /auth/register (not authenticated)
3. User enters display name: "John"
4. User taps "Register with Touch ID" button
5. Frontend calls POST /api/auth/register-options
   - Server generates challenge
   - Returns challenge + RP ID + user ID
6. Frontend calls startRegistration() from @simplewebauthn/browser
7. iOS prompts: "Touch ID for eatwhatleh.app"
8. User authenticates with fingerprint
9. Authenticator generates key pair
   - Private key stored in Secure Enclave (never leaves device)
   - Public key returned to frontend
10. Frontend posts credential to POST /api/auth/register-verify
11. Server verifies attestation using @simplewebauthn/server
12. Server stores: user + authenticator in database
13. Server creates JWT session (7-day expiry)
14. Server sets HTTP-only cookie
15. User redirected to / (main page)
16. Session valid for 7 days
```

### Login Flow (Face ID on iPhone)

```
1. User visits eatwhatleh.app on iPhone
2. Redirected to /auth/login (no session)
3. User sees "Login with Face ID" button
4. User taps button
5. Frontend calls POST /api/auth/login-options
   - Server retrieves all registered authenticators
   - Generates challenge
   - Returns challenge + allowed credentials
6. Frontend calls startAuthentication() from @simplewebauthn/browser
7. iOS prompts: "Face ID for eatwhatleh.app"
8. User looks at phone (Face ID scan)
9. Authenticator signs challenge with private key
10. Frontend posts response to POST /api/auth/login-verify
11. Server verifies:
    - Challenge signature matches
    - Counter incremented (prevents replay attacks)
    - User ID from credential matches database
12. Server creates new JWT session
13. Server sets HTTP-only cookie (7-day expiry)
14. User redirected to /
15. User sees their places
```

### Multi-Authenticator Registration

```
Scenario: User wants to add MacBook authenticator

1. User logged in on iPhone (primary device)
2. User opens eatwhatleh.app on MacBook
3. MacBook redirected to /auth/login
4. User doesn't have MacBook registere yet
5. User taps "Add this device" link
6. User enters existing account email/username
7. Backend verifies account exists
8. User completes registration flow on MacBook
9. MacBook authenticator added to user's account
10. Both iPhone and MacBook can now log in
11. User can see both devices in Settings → Authenticators
```

### Session Expiry Flow

```
1. User logged in 7 days ago
2. User opens app today
3. proxy.ts checks session cookie
4. JWT expired (>7 days old)
5. proxy.ts redirects to /auth/login
6. User sees "Session expired, please log in again"
7. User taps "Login with Face ID"
8. New session created (7 days from now)
9. User back in app
```

### Logout Flow

```
1. User clicks "Logout" in settings
2. Frontend calls POST /api/auth/logout
3. Server clears session cookie
4. Server returns success
5. Frontend redirects to /auth/login
6. User logged out
```

## Technical Requirements

### Database Schema

```sql
-- Users table
CREATE TABLE IF NOT EXISTS users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  username TEXT NOT NULL UNIQUE,
  display_name TEXT NOT NULL,
  created_at INTEGER NOT NULL DEFAULT (strftime('%s', 'now')),
  updated_at INTEGER NOT NULL DEFAULT (strftime('%s', 'now'))
);

CREATE INDEX idx_users_username ON users(username);

-- Authenticators table
CREATE TABLE IF NOT EXISTS authenticators (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id INTEGER NOT NULL,
  credential_id TEXT NOT NULL UNIQUE,  -- Base64URL encoded
  credential_public_key BLOB NOT NULL, -- Raw bytes
  counter INTEGER NOT NULL DEFAULT 0,
  credential_device_type TEXT NOT NULL,  -- 'singleDevice' or 'multiDevice'
  credential_backed_up INTEGER NOT NULL DEFAULT 0,  -- 0=false, 1=true
  transports TEXT,  -- JSON array: ["internal", "usb", "nfc", "ble"]
  created_at INTEGER NOT NULL DEFAULT (strftime('%s', 'now')),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE INDEX idx_authenticators_user_id ON authenticators(user_id);
CREATE INDEX idx_authenticators_credential_id ON authenticators(credential_id);
```

### TypeScript Types

```typescript
// lib/db.ts
export interface User {
  id: number;
  username: string;
  display_name: string;
  created_at: number;
  updated_at: number;
}

export interface Authenticator {
  id: number;
  user_id: number;
  credential_id: string;  // Base64URL encoded
  credential_public_key: Buffer;
  counter: number;
  credential_device_type: string;
  credential_backed_up: number;
  transports: string;  // JSON array as string
  created_at: number;
}

// Session payload
export interface SessionPayload {
  userId: number;
  username: string;
  exp: number;  // Expiry timestamp
  iat: number;  // Issued at timestamp
}

// WebAuthn challenge (stored temporarily)
export interface Challenge {
  username: string;
  challenge: string;  // Base64URL encoded
  timestamp: number;
}
```

### WebAuthn Configuration

```typescript
// lib/auth.ts
import { 
  generateRegistrationOptions, 
  verifyRegistrationResponse,
  generateAuthenticationOptions,
  verifyAuthenticationResponse
} from '@simplewebauthn/server';

export const rpName = 'EatWhatLeh';
export const rpID = process.env.RP_ID || 'localhost';  // Production: eatwhatleh.app
export const origin = process.env.ORIGIN || `http://localhost:3000`;  // Production: https://eatwhatleh.app

// JWT secret (must be in env)
export const JWT_SECRET = process.env.JWT_SECRET;
if (!JWT_SECRET) {
  throw new Error('JWT_SECRET environment variable required');
}

// Session duration
export const SESSION_DURATION = 7 * 24 * 60 * 60;  // 7 days in seconds
```

### Registration Options API

```typescript
// app/api/auth/register-options/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { generateRegistrationOptions } from '@simplewebauthn/server';
import { rpName, rpID, origin } from '@/lib/auth';
import { userDB } from '@/lib/db';

export async function POST(request: NextRequest) {
  const { username, displayName } = await request.json();
  
  // Check if username exists
  const existingUser = userDB.findByUsername(username);
  if (existingUser) {
    return NextResponse.json(
      { error: 'Username already exists' }, 
      { status: 400 }
    );
  }
  
  // Generate WebAuthn challenge
  const options = await generateRegistrationOptions({
    rpName,
    rpID,
    userName: username,
    userDisplayName: displayName,
    attestationType: 'none',
    authenticatorSelection: {
      residentKey: 'preferred',
      userVerification: 'preferred',
      authenticatorAttachment: 'platform',  // Prefer platform authenticators
    },
  });
  
  // Store challenge temporarily (in-memory map or Redis in production)
  challengeStore.set(username, {
    challenge: options.challenge,
    timestamp: Date.now()
  });
  
  return NextResponse.json(options);
}
```

### Registration Verify API

```typescript
// app/api/auth/register-verify/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { verifyRegistrationResponse } from '@simplewebauthn/server';
import { rpID, origin } from '@/lib/auth';
import { userDB, authenticatorDB } from '@/lib/db';
import { createSession } from '@/lib/auth';
import { isoBase64URL } from '@simplewebauthn/server/helpers';

export async function POST(request: NextRequest) {
  const { username, displayName, credential } = await request.json();
  
  // Retrieve challenge
  const storedChallenge = challengeStore.get(username);
  if (!storedChallenge) {
    return NextResponse.json(
      { error: 'Challenge not found or expired' }, 
      { status: 400 }
    );
  }
  
  // Verify attestation
  let verification;
  try {
    verification = await verifyRegistrationResponse({
      response: credential,
      expectedChallenge: storedChallenge.challenge,
      expectedOrigin: origin,
      expectedRPID: rpID,
    });
  } catch (error) {
    return NextResponse.json(
      { error: `Verification failed: ${error.message}` }, 
      { status: 400 }
    );
  }
  
  if (!verification.verified) {
    return NextResponse.json(
      { error: 'Verification failed' }, 
      { status: 400 }
    );
  }
  
  // Create user
  const user = userDB.create({
    username,
    display_name: displayName
  });
  
  // Store authenticator
  const { registrationInfo } = verification;
  authenticatorDB.create({
    user_id: user.id,
    credential_id: isoBase64URL.fromBuffer(registrationInfo.credentialID),
    credential_public_key: Buffer.from(registrationInfo.credentialPublicKey),
    counter: registrationInfo.counter ?? 0,  // CRITICAL: Use ?? 0
    credential_device_type: registrationInfo.credentialDeviceType,
    credential_backed_up: registrationInfo.credentialBackedUp ? 1 : 0,
    transports: JSON.stringify(credential.response.transports || [])
  });
  
  // Clean up challenge
  challengeStore.delete(username);
  
  // Create session
  const token = createSession({ userId: user.id, username: user.username });
  
  // Set HTTP-only cookie
  const response = NextResponse.json({ success: true, userId: user.id });
  response.cookies.set('session', token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    maxAge: SESSION_DURATION
  });
  
  return response;
}
```

### Login Options API

```typescript
// app/api/auth/login-options/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { generateAuthenticationOptions } from '@simplewebauthn/server';
import { rpID } from '@/lib/auth';
import { userDB, authenticatorDB } from '@/lib/db';
import { isoBase64URL } from '@simplewebauthn/server/helpers';

export async function POST(request: NextRequest) {
  const { username } = await request.json();
  
  // Find user
  const user = userDB.findByUsername(username);
  if (!user) {
    // Security: Don't reveal if user exists
    return NextResponse.json(
      { error: 'Invalid credentials' }, 
      { status: 401 }
    );
  }
  
  // Get user's authenticators
  const authenticators = authenticatorDB.findByUserId(user.id);
  if (authenticators.length === 0) {
    return NextResponse.json(
      { error: 'No authenticators registered' }, 
      { status: 400 }
    );
  }
  
  // Generate authentication challenge
  const options = await generateAuthenticationOptions({
    rpID,
    allowCredentials: authenticators.map(auth => ({
      id: isoBase64URL.toBuffer(auth.credential_id),
      type: 'public-key',
      transports: JSON.parse(auth.transports || '[]')
    })),
    userVerification: 'preferred',
  });
  
  // Store challenge
  challengeStore.set(username, {
    challenge: options.challenge,
    timestamp: Date.now()
  });
  
  return NextResponse.json(options);
}
```

### Login Verify API

```typescript
// app/api/auth/login-verify/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { verifyAuthenticationResponse } from '@simplewebauthn/server';
import { rpID, origin } from '@/lib/auth';
import { userDB, authenticatorDB } from '@/lib/db';
import { createSession } from '@/lib/auth';
import { isoBase64URL } from '@simplewebauthn/server/helpers';

export async function POST(request: NextRequest) {
  const { username, credential } = await request.json();
  
  // Retrieve challenge
  const storedChallenge = challengeStore.get(username);
  if (!storedChallenge) {
    return NextResponse.json(
      { error: 'Challenge not found or expired' }, 
      { status: 400 }
    );
  }
  
  // Find user
  const user = userDB.findByUsername(username);
  if (!user) {
    return NextResponse.json(
      { error: 'Invalid credentials' }, 
      { status: 401 }
    );
  }
  
  // Find authenticator by credential ID
  const credentialId = isoBase64URL.fromBuffer(credential.id);
  const authenticator = authenticatorDB.findByCredentialId(credentialId);
  if (!authenticator || authenticator.user_id !== user.id) {
    return NextResponse.json(
      { error: 'Authenticator not found' }, 
      { status: 401 }
    );
  }
  
  // Verify assertion
  let verification;
  try {
    verification = await verifyAuthenticationResponse({
      response: credential,
      expectedChallenge: storedChallenge.challenge,
      expectedOrigin: origin,
      expectedRPID: rpID,
      authenticator: {
        credentialID: isoBase64URL.toBuffer(authenticator.credential_id),
        credentialPublicKey: authenticator.credential_public_key,
        counter: authenticator.counter ?? 0  // CRITICAL: Use ?? 0
      }
    });
  } catch (error) {
    return NextResponse.json(
      { error: `Verification failed: ${error.message}` }, 
      { status: 400 }
    );
  }
  
  if (!verification.verified) {
    return NextResponse.json(
      { error: 'Verification failed' }, 
      { status: 401 }
    );
  }
  
  // Update counter (prevents replay attacks)
  authenticatorDB.updateCounter(
    authenticator.id, 
    verification.authenticationInfo.newCounter ?? 0
  );
  
  // Clean up challenge
  challengeStore.delete(username);
  
  // Create session
  const token = createSession({ userId: user.id, username: user.username });
  
  // Set HTTP-only cookie
  const response = NextResponse.json({ success: true, userId: user.id });
  response.cookies.set('session', token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    maxAge: SESSION_DURATION
  });
  
  return response;
}
```

### Session Management

```typescript
// lib/auth.ts
import jwt from 'jsonwebtoken';
import { cookies } from 'next/headers';

export function createSession(payload: { userId: number; username: string }): string {
  return jwt.sign(
    payload,
    JWT_SECRET,
    { expiresIn: SESSION_DURATION }
  );
}

export async function getSession(): Promise<SessionPayload | null> {
  const cookieStore = await cookies();
  const token = cookieStore.get('session')?.value;
  
  if (!token) return null;
  
  try {
    const decoded = jwt.verify(token, JWT_SECRET) as SessionPayload;
    return decoded;
  } catch (error) {
    // Invalid or expired token
    return null;
  }
}

export async function clearSession(): Promise<void> {
  const cookieStore = await cookies();
  cookieStore.delete('session');
}
```

### Route Protection (proxy.ts)

```typescript
// proxy.ts (Next.js 16 renamed from middleware.ts)
import { NextRequest, NextResponse } from 'next/server';
import { getSession } from '@/lib/auth';

export async function proxy(request: NextRequest) {
  const { pathname } = request.nextUrl;
  
  // Public routes (no authentication required)
  const publicRoutes = [
    '/auth/register',
    '/auth/login',
    '/auth/error'
  ];
  
  if (publicRoutes.includes(pathname)) {
    return NextResponse.next();
  }
  
  // Check session
  const session = await getSession();
  
  if (!session) {
    // Redirect to login
    return NextResponse.redirect(new URL('/auth/login', request.url));
  }
  
  // Authenticated, continue
  return NextResponse.next();
}

export const config = {
  matcher: [
    '/((?!api/auth|_next/static|_next/image|favicon.ico|.*\\.png$).*)',
  ]
};
```

## UI Components

### Register Page

```tsx
// app/auth/register/page.tsx
'use client';

import { useState } from 'react';
import { useRouter } from 'next/navigation';
import { startRegistration } from '@simplewebauthn/browser';

export default function RegisterPage() {
  const router = useRouter();
  const [username, setUsername] = useState('');
  const [displayName, setDisplayName] = useState('');
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState('');

  async function handleRegister(e: React.FormEvent) {
    e.preventDefault();
    setLoading(true);
    setError('');

    try {
      // Get registration options
      const optionsRes = await fetch('/api/auth/register-options', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ username, displayName })
      });

      if (!optionsRes.ok) {
        const { error } = await optionsRes.json();
        throw new Error(error);
      }

      const options = await optionsRes.json();

      // Call WebAuthn API
      const credential = await startRegistration(options);

      // Verify credential
      const verifyRes = await fetch('/api/auth/register-verify', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ username, displayName, credential })
      });

      if (!verifyRes.ok) {
        const { error } = await verifyRes.json();
        throw new Error(error);
      }

      // Success - redirect to main page
      router.push('/');
    } catch (err: any) {
      setError(err.message || 'Registration failed');
    } finally {
      setLoading(false);
    }
  }

  return (
    <div className="min-h-screen flex items-center justify-center p-4">
      <div className="max-w-md w-full bg-white dark:bg-gray-800 rounded-lg shadow-lg p-8">
        <h1 className="text-3xl font-bold mb-6">Create Account</h1>
        
        <form onSubmit={handleRegister} className="space-y-4">
          <div>
            <label className="block text-sm font-medium mb-2">
              Username
            </label>
            <input
              type="text"
              value={username}
              onChange={(e) => setUsername(e.target.value)}
              required
              className="w-full px-4 py-3 border rounded-lg text-base"
              placeholder="john_doe"
            />
          </div>

          <div>
            <label className="block text-sm font-medium mb-2">
              Display Name
            </label>
            <input
              type="text"
              value={displayName}
              onChange={(e) => setDisplayName(e.target.value)}
              required
              className="w-full px-4 py-3 border rounded-lg text-base"
              placeholder="John Doe"
            />
          </div>

          {error && (
            <div className="bg-red-50 text-red-600 p-3 rounded-lg text-sm">
              {error}
            </div>
          )}

          <button
            type="submit"
            disabled={loading}
            className="w-full bg-blue-500 text-white py-4 rounded-lg font-semibold text-base hover:bg-blue-600 disabled:opacity-50 min-h-[48px]"
          >
            {loading ? 'Registering...' : '🔐 Register with Biometrics'}
          </button>
        </form>

        <p className="text-center text-sm text-gray-600 mt-6">
          Already have an account?{' '}
          <a href="/auth/login" className="text-blue-500 hover:underline">
            Log in
          </a>
        </p>

        <div className="mt-6 p-4 bg-blue-50 dark:bg-blue-900/20 rounded-lg">
          <p className="text-xs text-gray-600 dark:text-gray-400">
            🔒 Your biometric data never leaves your device. We use WebAuthn for secure, passwordless authentication.
          </p>
        </div>
      </div>
    </div>
  );
}
```

### Login Page

```tsx
// app/auth/login/page.tsx
'use client';

import { useState } from 'react';
import { useRouter } from 'next/navigation';
import { startAuthentication } from '@simplewebauthn/browser';

export default function LoginPage() {
  const router = useRouter();
  const [username, setUsername] = useState('');
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState('');

  async function handleLogin(e: React.FormEvent) {
    e.preventDefault();
    setLoading(true);
    setError('');

    try {
      // Get authentication options
      const optionsRes = await fetch('/api/auth/login-options', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ username })
      });

      if (!optionsRes.ok) {
        const { error } = await optionsRes.json();
        throw new Error(error);
      }

      const options = await optionsRes.json();

      // Call WebAuthn API
      const credential = await startAuthentication(options);

      // Verify credential
      const verifyRes = await fetch('/api/auth/login-verify', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ username, credential })
      });

      if (!verifyRes.ok) {
        const { error } = await verifyRes.json();
        throw new Error(error);
      }

      // Success - redirect to main page
      router.push('/');
    } catch (err: any) {
      setError(err.message || 'Login failed');
    } finally {
      setLoading(false);
    }
  }

  return (
    <div className="min-h-screen flex items-center justify-center p-4">
      <div className="max-w-md w-full bg-white dark:bg-gray-800 rounded-lg shadow-lg p-8">
        <h1 className="text-3xl font-bold mb-6">Welcome Back</h1>
        
        <form onSubmit={handleLogin} className="space-y-4">
          <div>
            <label className="block text-sm font-medium mb-2">
              Username
            </label>
            <input
              type="text"
              value={username}
              onChange={(e) => setUsername(e.target.value)}
              required
              className="w-full px-4 py-3 border rounded-lg text-base"
              placeholder="john_doe"
            />
          </div>

          {error && (
            <div className="bg-red-50 text-red-600 p-3 rounded-lg text-sm">
              {error}
            </div>
          )}

          <button
            type="submit"
            disabled={loading}
            className="w-full bg-blue-500 text-white py-4 rounded-lg font-semibold text-base hover:bg-blue-600 disabled:opacity-50 min-h-[48px]"
          >
            {loading ? 'Logging in...' : '🔓 Login with Biometrics'}
          </button>
        </form>

        <p className="text-center text-sm text-gray-600 mt-6">
          Don't have an account?{' '}
          <a href="/auth/register" className="text-blue-500 hover:underline">
            Register
          </a>
        </p>
      </div>
    </div>
  );
}
```

### Authenticator Management

```tsx
// app/settings/authenticators/page.tsx
'use client';

import { useState, useEffect } from 'react';

interface AuthenticatorInfo {
  id: number;
  credential_device_type: string;
  credential_backed_up: boolean;
  created_at: number;
  transports: string[];
}

export default function AuthenticatorsPage() {
  const [authenticators, setAuthenticators] = useState<AuthenticatorInfo[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetchAuthenticators();
  }, []);

  async function fetchAuthenticators() {
    const res = await fetch('/api/auth/authenticators');
    if (res.ok) {
      const data = await res.json();
      setAuthenticators(data.authenticators);
    }
    setLoading(false);
  }

  async function removeAuthenticator(id: number) {
    if (!confirm('Remove this authenticator? You will need another device to log in.')) {
      return;
    }

    const res = await fetch(`/api/auth/authenticators/${id}`, {
      method: 'DELETE'
    });

    if (res.ok) {
      fetchAuthenticators();
    }
  }

  if (loading) return <div>Loading...</div>;

  return (
    <div className="max-w-2xl mx-auto p-4">
      <h1 className="text-2xl font-bold mb-6">Your Authenticators</h1>

      <div className="space-y-4">
        {authenticators.map(auth => (
          <div key={auth.id} className="border rounded-lg p-4 flex items-center justify-between">
            <div>
              <div className="font-medium">
                {auth.credential_device_type === 'singleDevice' ? '📱 This Device' : '☁️ Multi-Device'}
              </div>
              <div className="text-sm text-gray-600">
                Registered: {new Date(auth.created_at * 1000).toLocaleDateString()}
              </div>
              <div className="text-xs text-gray-500">
                Backed up: {auth.credential_backed_up ? 'Yes' : 'No'}
              </div>
            </div>
            
            {authenticators.length > 1 && (
              <button
                onClick={() => removeAuthenticator(auth.id)}
                className="text-red-500 hover:text-red-600 text-sm"
              >
                Remove
              </button>
            )}
          </div>
        ))}
      </div>

      {authenticators.length === 0 && (
        <p className="text-gray-600">No authenticators registered.</p>
      )}
    </div>
  );
}
```

## Edge Cases

### 1. Browser Doesn't Support WebAuthn
**Scenario:** User on old browser without WebAuthn API
**Handling:**
- Detect with `window.PublicKeyCredential`
- Show error message
- Suggest upgrading browser
- Provide link to supported browsers

### 2. User Cancels Biometric Prompt
**Scenario:** User taps cancel on Face ID/Touch ID prompt
**Handling:**
- Catch `NotAllowedError` exception
- Show friendly message: "Biometric authentication cancelled"
- Allow retry
- No error logged (user action, not failure)

### 3. Counter Mismatch (Replay Attack)
**Scenario:** Authenticator counter decreased (cloned credential)
**Handling:**
- Verification fails in verifyAuthenticationResponse
- Return 401 error
- Log security event
- Notify user of suspicious activity

### 4. Lost Device
**Scenario:** User loses phone with only authenticator
**Handling:**
- User must register from another device
- Account recovery flow (email-based, future PRP)
- Multiple authenticators prevent lockout
- Recommend 2+ authenticators

### 5. Expired Session
**Scenario:** User returns after 7+ days
**Handling:**
- proxy.ts detects expired JWT
- Redirect to /auth/login
- Show message: "Session expired, please log in"
- User re-authenticates
- New 7-day session created

### 6. Multiple Tabs Open
**Scenario:** User logs out in one tab, other tabs still open
**Handling:**
- Cookie cleared affects all tabs
- Other tabs show 401 on next API call
- Frontend redirects to login
- User sees logout message

### 7. Username Already Exists
**Scenario:** Registration with taken username
**Handling:**
- Check before generating challenge
- Return 400 error early
- Clear error message: "Username already exists"
- User chooses different username

### 8. Challenge Expired
**Scenario:** User takes >5 minutes to complete flow
**Handling:**
- Challenge expires after 5 minutes
- Verification fails
- Error: "Challenge expired, please try again"
- User restarts flow

### 9. Cross-Origin Request
**Scenario:** API called from different domain
**Handling:**
- CORS configured for same-origin only
- Requests from other origins blocked
- WebAuthn verification checks expectedOrigin
- Security measure against phishing

### 10. Database Connection Lost
**Scenario:** SQLite database file locked/unavailable
**Handling:**
- Catch database errors
- Return 500 error
- Log error details
- Show user-friendly message
- Retry logic in frontend

## Acceptance Criteria

### Registration Requirements
- [ ] User can register with biometric authenticator
- [ ] User can register with security key
- [ ] Username must be unique
- [ ] Display name required
- [ ] Challenge generated and verified
- [ ] Public key stored correctly
- [ ] Session created after successful registration
- [ ] Redirect to main page after registration

### Login Requirements
- [ ] User can log in with registered authenticator
- [ ] Challenge presented to correct authenticators only
- [ ] Assertion verified correctly
- [ ] Counter incremented on each login
- [ ] Session created with 7-day expiry
- [ ] HTTP-only cookie set
- [ ] Redirect to main page after login

### Session Management Requirements
- [ ] Session valid for 7 days
- [ ] Session cleared on logout
- [ ] Expired sessions redirect to login
- [ ] JWT signed with secret
- [ ] JWT includes userId and username
- [ ] Session checked by proxy.ts

### Route Protection Requirements
- [ ] Unauthenticated users redirected to /auth/login
- [ ] /auth/* routes public
- [ ] Static assets accessible without auth
- [ ] API routes protected (except /api/auth/*)
- [ ] Authenticated users access all routes

### Security Requirements
- [ ] Credentials domain-bound (WebAuthn)
- [ ] Private keys never leave device
- [ ] Public keys stored in database
- [ ] Counter prevents replay attacks
- [ ] HTTP-only cookies (no JS access)
- [ ] Secure flag in production
- [ ] SameSite=lax prevents CSRF

### Multi-Authenticator Requirements
- [ ] Users can register multiple authenticators
- [ ] Each authenticator has unique credential_id
- [ ] All authenticators can log in
- [ ] User can view authenticators list
- [ ] User can remove authenticator (if >1)
- [ ] Cannot remove last authenticator

## Testing Requirements

### Unit Tests

```typescript
// tests/auth.test.ts
import { describe, test, expect } from 'vitest';
import { createSession, verifySession } from '@/lib/auth';

describe('Session Management', () => {
  test('creates valid JWT token', () => {
    const token = createSession({ userId: 1, username: 'test' });
    expect(token).toBeTruthy();
    expect(typeof token).toBe('string');
  });

  test('token contains userId and username', () => {
    const token = createSession({ userId: 1, username: 'test' });
    const decoded = jwt.verify(token, JWT_SECRET);
    expect(decoded.userId).toBe(1);
    expect(decoded.username).toBe('test');
  });

  test('session expires after 7 days', () => {
    const token = createSession({ userId: 1, username: 'test' });
    const decoded = jwt.verify(token, JWT_SECRET);
    const expiryDate = new Date(decoded.exp * 1000);
    const now = new Date();
    const daysDiff = (expiryDate - now) / (1000 * 60 * 60 * 24);
    expect(daysDiff).toBeCloseTo(7, 0);
  });
});
```

### Playwright E2E Tests

```typescript
// tests/13-authentication.spec.ts
import { test, expect } from '@playwright/test';

test.describe('WebAuthn Authentication', () => {
  // Setup virtual authenticator
  test.beforeEach(async ({ page, context }) => {
    await context.addAuthenticatorOptions({
      isUserVerified: true,
      hasUserVerification: true,
      hasResidentKey: true,
    });
  });

  test('register new user with virtual authenticator', async ({ page }) => {
    await page.goto('/auth/register');
    
    await page.fill('input[name="username"]', 'testuser');
    await page.fill('input[name="displayName"]', 'Test User');
    await page.click('button[type="submit"]');
    
    // Should redirect to main page after successful registration
    await expect(page).toHaveURL('/');
  });

  test('login existing user', async ({ page }) => {
    // First register
    await page.goto('/auth/register');
    await page.fill('input[name="username"]', 'logintest');
    await page.fill('input[name="displayName"]', 'Login Test');
    await page.click('button[type="submit"]');
    await expect(page).toHaveURL('/');
    
    // Log out
    await page.click('button:has-text("Logout")');
    await expect(page).toHaveURL('/auth/login');
    
    // Log in again
    await page.fill('input[name="username"]', 'logintest');
    await page.click('button[type="submit"]');
    await expect(page).toHaveURL('/');
  });

  test('session persists across page reloads', async ({ page }) => {
    // Register and login
    await page.goto('/auth/register');
    await page.fill('input[name="username"]', 'sessiontest');
    await page.fill('input[name="displayName"]', 'Session Test');
    await page.click('button[type="submit"]');
    await expect(page).toHaveURL('/');
    
    // Reload page
    await page.reload();
    
    // Should still be on main page (not redirected to login)
    await expect(page).toHaveURL('/');
  });

  test('unauthenticated access redirects to login', async ({ page }) => {
    await page.goto('/');
    
    // Should redirect to login page
    await expect(page).toHaveURL('/auth/login');
  });

  test('cannot register duplicate username', async ({ page }) => {
    // First registration
    await page.goto('/auth/register');
    await page.fill('input[name="username"]', 'duplicate');
    await page.fill('input[name="displayName"]', 'Duplicate Test');
    await page.click('button[type="submit"]');
    await expect(page).toHaveURL('/');
    
    // Logout
    await page.click('button:has-text("Logout")');
    
    // Try to register again with same username
    await page.goto('/auth/register');
    await page.fill('input[name="username"]', 'duplicate');
    await page.fill('input[name="displayName"]', 'Duplicate Test 2');
    await page.click('button[type="submit"]');
    
    // Should see error message
    await expect(page.locator('text=Username already exists')).toBeVisible();
  });

  test('logout clears session', async ({ page }) => {
    // Register and login
    await page.goto('/auth/register');
    await page.fill('input[name="username"]', 'logouttest');
    await page.fill('input[name="displayName"]', 'Logout Test');
    await page.click('button[type="submit"]');
    await expect(page).toHaveURL('/');
    
    // Logout
    await page.click('button:has-text("Logout")');
    await expect(page).toHaveURL('/auth/login');
    
    // Try to access protected route
    await page.goto('/');
    
    // Should redirect back to login
    await expect(page).toHaveURL('/auth/login');
  });
});
```

## Out of Scope

1. **Password-Based Authentication** - WebAuthn only, no passwords
2. **Password Reset Flow** - N/A (passwordless)
3. **Email Verification** - Not required for WebAuthn
4. **Social Login (OAuth)** - Google/Facebook/etc. not included
5. **Two-Factor Authentication (2FA)** - WebAuthn itself is phishing-resistant
6. **Account Recovery (Lost Device)** - Future PRP
7. **Single Sign-On (SSO)** - Enterprise feature, not MVP
8. **Session Refresh Tokens** - 7-day JWT sufficient for now

## Success Metrics

### Adoption Metrics
- [ ] 95%+ users successfully register
- [ ] <5% registration abandonment rate
- [ ] 98%+ successful login attempts
- [ ] 0% password-related support tickets

### Performance Metrics
- [ ] Registration completes in <30 seconds
- [ ] Login completes in <5 seconds
- [ ] WebAuthn API response <2 seconds
- [ ] Session check <10ms

### Security Metrics
- [ ] 0 credential stuffing attacks (impossible without passwords)
- [ ] 0 phishing success (domain-bound credentials)
- [ ] 100% credentials backed by biometrics or hardware
- [ ] 0 password breaches (no passwords stored)

### User Satisfaction Metrics
- [ ] 90%+ prefer passwordless over passwords
- [ ] 85%+ find biometric login convenient
- [ ] <2% request password option
- [ ] 95%+ trust security of WebAuthn

---

**Version:** 1.0
**Last Updated:** February 9, 2026
**Dependencies:** @simplewebauthn/server, @simplewebauthn/browser, jsonwebtoken, better-sqlite3
**Related PRPs:** All features (authentication is foundational for user isolation)
