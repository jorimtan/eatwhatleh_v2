# EatWhatLeh App - AI Agent Instructions

## Architecture Overview

This is a **Next.js 16** meal finder application with WebAuthn authentication, using **better-sqlite3** for data persistence and **Playwright** for E2E testing. All operations use **Singapore timezone** (`Asia/Singapore`).

**CRITICAL: This is a mobile-first application** optimized for mobile browsers. All UI components, interactions, and features must prioritize mobile browser experience.

### Core Stack
- **Frontend**: Next.js App Router, React 19, Tailwind CSS 4 (mobile-first responsive)
- **Backend**: Next.js API routes (no separate server)
- **Database**: SQLite via `better-sqlite3` (`eatwhatleh.db` in project root)
- **Auth**: WebAuthn/Passkeys with JWT sessions (no passwords)
- **Testing**: Playwright E2E tests (include mobile viewport testing)
- **UI**: Touch-optimized, responsive design (320px mobile → 4K desktop)

## Critical Patterns

### 1. Authentication Flow (WebAuthn/Passkeys)
- **WebAuthn only** - no traditional passwords
- Uses `@simplewebauthn/server` and `@simplewebauthn/browser` libraries
- Session tokens stored as HTTP-only cookies via `lib/auth.ts` (JWT with 7-day expiry)
- Proxy (`proxy.ts`) protects `/` routes (excludes `/auth/*` and public assets) - **Note**: Next.js v16 renamed `middleware.ts` to `proxy.ts`
- When modifying authenticator logic, **always use `?? 0` for counter field** to handle undefined values:
  ```typescript
  counter: authenticator.counter ?? 0
  ```

**WebAuthn Flow Pattern:**
1. Client calls `/api/auth/register-options` or `/api/auth/login-options` to get challenge
2. Client uses `@simplewebauthn/browser` to interact with authenticator
3. Client posts response to `/api/auth/register-verify` or `/api/auth/login-verify`
4. Server verifies response using `@simplewebauthn/server` and creates JWT session

**Buffer Encoding:** WebAuthn credentials require base64/base64url conversions. Use `isoBase64URL` from `@simplewebauthn/server/helpers` for credential_id handling.

**Proxy Pattern (Next.js v16):**
```typescript
// proxy.ts (formerly middleware.ts)
export function proxy(request: NextRequest) {
  // Request interception logic before routes are rendered
  const session = await getSession();
  if (!session) return NextResponse.redirect('/auth/login');
  return NextResponse.next();
}

export const config = {
  matcher: ['/((?!api|_next/static|_next/image|.*\\.png$).*)']
};
```
**Migration**: Use `npx @next/codemod@canary middleware-to-proxy .` to migrate from `middleware.ts`.

### 2. Database Architecture
**Single source of truth**: `lib/db.ts` exports all database interfaces and CRUD operations (~700 lines).

**Technology:** `better-sqlite3` - synchronous SQLite library (no async/await needed for DB operations). Database file: `eatwhatleh.db` in project root.

Key tables:
- `users` → `authenticators` (one-to-many)
- `users` → `places` → `dishes` (one-to-many chain)
- `places` ↔ `categories` (many-to-many via `places_categories`)
- `dishes` ↔ `tags` (many-to-many via `dishes_tags`)
- `users` → `categories` (one-to-many, user-customizable)
- `users` → `tags` (one-to-many, user-customizable)

**Schema Details:**
```sql
-- Places store: name, address, lat/lng (optional), price_level, notes
-- Dishes store: name, description, place_id
-- Categories: user-defined, default: thai, italian, korean, japanese
-- Tags: user-defined, default: halal, vegan, vegetarian
-- Distance calculated dynamically from user location, not stored
```

**When adding database features:**
- Add interface to `lib/db.ts` first
- Export DB object with CRUD methods (e.g., `placeDB`, `categoryDB`, `tagDB`)
- Use prepared statements for all queries (`db.prepare()`)
- Handle migrations with try-catch `ALTER TABLE` blocks in `db.exec()`
- **All DB operations are synchronous** - no promises/async needed for queries

### 3. Singapore Timezone (Mandatory)
All date/time operations **must** use `lib/timezone.ts`:
```typescript
import { getSingaporeNow, formatSingaporeDate } from '@/lib/timezone';
const now = getSingaporeNow(); // NOT new Date()
```
This applies to: place open hours, created/updated timestamps.

### 4. API Route Patterns
All API routes follow this structure:
```typescript
export async function GET/POST/PUT/DELETE(request: NextRequest) {
  const session = await getSession(); // Always check auth first
  if (!session) return NextResponse.json({ error: 'Not authenticated' }, { status: 401 });
  
  // For routes with params:
  const { id } = await params; // params is a Promise in Next.js 16
  
  // Use session.userId for all DB queries
}
```

**Core API Routes:**
- `GET /api/places` - List all user's places with filters
- `GET /api/places/random` - **Core feature**: Random place picker with filters
- `POST /api/places` - Create new place
- `PUT /api/places/[id]` - Update place
- `DELETE /api/places/[id]` - Delete place
- `GET /api/places/export` - Export all data as JSON
- `POST /api/places/import` - Import data from JSON
- `POST /api/places/search-nearby` - **Advanced**: Search Google Maps API
- `GET /api/dishes` - List dishes for a place
- `POST /api/dishes` - Add dish to place
- `GET /api/categories` - List user's custom categories
- `POST /api/categories` - Create custom category
- `GET /api/tags` - List user's custom tags
- `POST /api/tags` - Create custom tag

### 5. Feature-Rich Eatwhatleh Model
Places support: categories (thai/italian/korean/japanese, list is customizable by user), distance (near/medium/far, relative to user physical location based on km), price (low/medium/high, customizable by user).
Dishes support: tags (halal/vegan/vegetarian, list is customizable by user).

### 6. Random Picker (Core Feature)
**Primary use case**: When groups ask "What should we eat?" and nobody wants to decide.

**Implementation Pattern:**
```typescript
// GET /api/places/random accepts filters:
{
  categories?: string[],    // e.g., ['thai', 'japanese']
  tags?: string[],          // e.g., ['halal', 'vegetarian'] - filters by dish tags
  distance?: string[],      // e.g., ['near', 'medium']
  price?: string[]          // e.g., ['low', 'medium']
}
// Returns random place matching all filters
```

**Filtering Logic:**
- Categories filter at place level (place must have at least one matching category)
- Tags filter at dish level (place must have at least one dish with matching tags)
- Multiple filters combine with AND logic (all conditions must be met)
- Empty/no filters = pick from all available places

**UI Pattern:**
- Main page has filter toggles/checkboxes for each category/tag/distance/price
- Large "Pick for Me!" button triggers random selection
- Shows result with place details, selected categories, and available dishes

### 7. Google Maps API Integration (Advanced Feature)
**Purpose**: Discover nearby places within configurable radius and add to user's list.

**Implementation Requirements:**
- Use Google Places API (Nearby Search or Text Search)
- Store API key in environment variable: `GOOGLE_MAPS_API_KEY`
- Configurable search radius (default: 1km, 2km, 5km options)
- Search filters: cuisine type, price level, open now
- User geolocation obtained via browser Geolocation API

**API Route Pattern:**
```typescript
// POST /api/places/search-nearby
{
  lat: number,
  lng: number,
  radius: number,           // meters
  type?: string,            // 'restaurant', 'cafe', etc.
  keyword?: string          // cuisine type
}
// Returns array of Google Places results
// Each result includes: name, address, rating, price_level, photos
```

**Adding Place from Google Maps:**
- User selects from search results
- Pre-populate form with: name, address, price (from Google price_level)
- User manually assigns categories and adds dishes
- Store Google Place ID for potential future updates

**Geolocation Handling:**
- Request user permission via `navigator.geolocation.getCurrentPosition()`
- Store lat/lng in component state (not persisted to DB for privacy)
- Calculate distance between user location and saved places using Haversine formula
- Classify as near (<2km), medium (2-5km), far (>5km) - thresholds customizable per user

## Mobile-First Design Principles

**This application must be mobile browser friendly.** All features, UI components, and interactions should prioritize mobile experience.

### UI Requirements

**Touch Targets:**
- Minimum touch target size: 44x44px (iOS HIG) or 48x48px (Material Design)
- Adequate spacing between interactive elements (min 8px)
- No hover-dependent interactions (use tap/click only)
- Swipe gestures for expandable cards (optional enhancement)

**Typography:**
- Base font size: 16px (prevents iOS zoom on input focus)
- Readable line height: 1.5-1.6
- Sufficient contrast ratios (WCAG AA: 4.5:1 for normal text)

**Layout:**
- Mobile-first CSS (min-width media queries, not max-width)
- Single column layout on mobile (< 768px)
- Flexible grids for tablets/desktop
- Safe area insets for iOS notch/home indicator
- Fixed/sticky headers must account for mobile browser chrome

**Forms:**
- Large input fields (min 44px height)
- Appropriate input types (`type="email"`, `type="tel"`, `inputmode="decimal"`)
- No horizontal scrolling
- Clear error messages below inputs

**Performance:**
- Fast initial load (< 3s on 4G)
- Lazy load images
- Optimized bundle sizes
- Efficient re-renders (React.memo, useMemo where needed)

### Mobile-Specific Features

**Geolocation:**
- Browser Geolocation API (`navigator.geolocation`)
- More accurate on mobile devices
- Handle permission denied gracefully
- Show loading state during location fetch

**Responsive Breakpoints:**
```css
/* Mobile-first approach */
/* Base styles: 320px - 767px (mobile) */
@media (min-width: 768px) { /* Tablet */ }
@media (min-width: 1024px) { /* Desktop */ }
@media (min-width: 1440px) { /* Large desktop */ }
```

**Testing Requirements:**
- Test on iOS Safari (primary mobile browser)
- Test on Chrome Mobile (Android primary)
- Test on actual devices, not just emulators
- Playwright tests should include mobile viewport:
  ```typescript
  use: {
    ...devices['iPhone 13'],
    // or devices['Pixel 5']
  }
  ```

**Add to Home Screen (PWA-lite):**
- Proper meta tags for mobile browsers
- Apple touch icons
- Theme color meta tag
- Viewport meta tag: `<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=5">`

### Common Mobile Pitfalls to Avoid

❌ **Don't:**
- Use hover effects as primary interaction
- Make touch targets smaller than 44px
- Use horizontal scrolling
- Rely on multi-finger gestures (keep it simple)
- Use `user-scalable=no` (accessibility issue)
- Forget iOS safe area insets
- Use 300ms click delay (use touch-action: manipulation)

✅ **Do:**
- Design for thumb reach zones (bottom of screen easiest)
- Provide visual feedback on tap (active states)
- Use large, clear CTAs
- Optimize images for mobile (WebP, responsive images)
- Test on slow networks (throttle to 3G)
- Handle orientation changes
- Provide offline-friendly error messages

## Development Workflows

### Setup & Run
```bash
npm install
npm run dev           # Start dev server on :3000
npm run build         # Production build
npm run lint          # ESLint check
```

### Testing
```bash
npx playwright test                    # Run all E2E tests
npx playwright test --ui              # Interactive UI mode
npx playwright test tests/02-eatwhatleh-crud.spec.ts  # Single test file
npx playwright show-report            # View HTML report
```

**Virtual WebAuthn Authenticators:**
- Tests use virtual authenticators (configured in `playwright.config.ts` with Chromium flags)
- Set `timezoneId: 'Asia/Singapore'` in Playwright config to match app timezone
- Test files organized by feature (01-authentication, 02-eatwhatleh-crud, etc.) matching `USER_GUIDE.md`
- Helper class `tests/helpers.ts` provides reusable methods: `createPlace()`, `addDish()`, `createTag()`

### Database Management
```bash
# Inspect database (SQLite CLI)
sqlite3 eatwhatleh.db
```

## Project-Specific Conventions

### 1. Client vs Server Components
- Main pages (`app/page.tsx`, `app/settings/page.tsx`) are `'use client'` - they manage state and fetch from API routes
- API routes handle all database operations server-side
- Never import `lib/db.ts` directly in client components

### 2. Error Handling in API Routes
Always use null coalescing for potentially undefined database fields:
```typescript
counter: authenticator.counter ?? 0
```
Recent fix: `app/api/auth/login-verify/route.ts` lines 56 and 93.

### 3. Monolithic UI Pattern
Main eatwhatleh page (`app/page.tsx`) is a large client component with all features:
- Single file handles: places, dishes, tags, filtering, export/import
- State management via React hooks (no external state library)
- All API calls made directly from component using fetch
- Pattern chosen for simplicity over modularity - keep additions in this file unless creating new routes

### 4. Type Safety & Code Generation
Shared types live in `lib/db.ts` and are imported in both API routes and client components:
```typescript
import { Place, Dish, Tag } from '@/lib/db';
```

**GitHub Copilot Integration:**
- `PRPs/` directory contains detailed prompt files for guided feature development
- `USER_GUIDE.md` provides comprehensive 2000+ line documentation of all features
- Use these as reference when adding features or fixing bugs

## Key Integration Points

### Export/Import
- `GET /api/places/export` returns JSON with places, dishes, and tags
- `POST /api/places/import` accepts same format, remaps IDs, preserves relationships

## Common Pitfalls

1. **Don't use `new Date()` directly** - always use `getSingaporeNow()` from `lib/timezone.ts`
2. **params is async in Next.js 16** - use `const { id } = await params`
3. **Database fields can be null/undefined** - use `?? 0` or `|| null` when passing to functions
4. **WebAuthn credentials use base64/base64url encoding** - buffer conversions required

## File Reference

- **Auth**: `lib/auth.ts`, `proxy.ts` (v16+, formerly `middleware.ts`), `app/api/auth/**`
- **Database**: `lib/db.ts` (single file, ~700 lines)
- **Timezone**: `lib/timezone.ts`
- **Main UI**: `app/page.tsx` (~2200 lines, feature-rich)
- **API Routes**: `app/api/**/*.ts` (RESTful structure)
- **Tests**: `tests/*.spec.ts`, `tests/helpers.ts`
- **Documentation**: `USER_GUIDE.md` (comprehensive 2000+ line feature guide)
