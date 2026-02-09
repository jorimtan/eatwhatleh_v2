# PRP-12: Mobile-First Optimization

## Feature Overview

Mobile-First Optimization ensures EatWhatLeh delivers an excellent user experience on mobile browsers (iOS Safari and Chrome Mobile), which are the primary platforms for meal decision-making. This foundational design philosophy encompasses touch-optimized interfaces, responsive layouts, performance optimization, and mobile-specific features like GPS integration, all while maintaining desktop compatibility.

**Key Capabilities:**
- Touch target sizing (44x44px iOS, 48x48px Android minimum)
- Responsive layouts (320px mobile → 4K desktop)
- Mobile browser optimizations (no zoom, fast tap response)
- GPS/geolocation integration for accurate location
- Performance targets (<3s load on 4G networks)
- iOS Safari and Chrome Mobile compatibility
- Offline-friendly error handling
- Progressive Web App (PWA) features

## User Stories

### Primary Users
1. **On-the-Go Decider** - Someone using phone while out with friends
2. **Commuter User** - Person checking app on train/bus
3. **One-Handed User** - Someone holding phone in one hand while walking
4. **Low-Signal User** - User on slow mobile network

### User Stories

**As an on-the-go decider**, I want to:
- Quickly tap buttons without missing
- See all info without zooming
- Make fast decisions in busy environments
- Use app while walking
- Tap "Pick for Me!" with thumb easily

**As a commuter user**, I want to:
- App loads fast on 4G/5G
- Minimal data usage
- Works in both portrait and landscape
- Readable text on small screen
- No accidental taps while moving

**As a one-handed user**, I want to:
- Reach buttons with thumb
- Bottom-heavy navigation
- Large tap targets
- No tiny checkboxes
- Swipe-friendly gestures

**As a low-signal user**, I want to:
- App works on slow connections
- Cached data when offline
- Clear loading states
- Graceful error messages
- Content-first loading

## User Flow

### First Mobile Visit (iOS Safari)

```
1. User opens URL on iPhone
2. Page loads with mobile viewport
3. No horizontal scrolling
4. Text readable without zoom
5. "Add to Home Screen" prompt appears (optional)
6. User adds to home screen
7. Icon appears like native app
8. Opens in full-screen mode (no browser chrome)
9. Splash screen shows while loading
10. Main page renders mobile-optimized
```

### Touch Interaction Flow

```
1. User taps "Add New Place" button
   - Button size: 48x48px minimum
   - Feedback: Button scales down (active state)
   - No delay: touch-action: manipulation
2. Form appears with large input fields
   - Input height: 44px minimum
   - Font size: 16px (no iOS zoom)
   - Tap anywhere on label → focuses input
3. User taps checkboxes to select categories
   - Checkbox + label = 48px tap target
   - Visual feedback on tap
   - Easy to hit even while moving
4. User taps "Save" button
   - Large button (full width on mobile)
   - Clear active state
   - Success message appears
```

### Responsive Layout Adaptation

```
Device: iPhone SE (320px wide)
- Single column layout
- Full-width buttons
- Stacked filter sections
- Bottom navigation bar
- Large text (16px+)

Device: iPad (768px wide)
- Two column layout
- Filters in sidebar
- Larger place cards
- More whitespace

Device: Desktop (1920px wide)
- Three/four column grid
- Persistent sidebar
- Hover states active
- Keyboard shortcuts enabled
```

### GPS on Mobile

```
1. User opens app on mobile (better GPS)
2. App requests location permission
3. Mobile OS shows permission dialog
4. User grants permission
5. GPS acquires precise location (accuracy <20m)
6. All distance calculations accurate
7. "Near" filter shows truly nearby places
8. Location updates as user moves
9. Battery-efficient location tracking
```

### Slow Network Experience

```
1. User on 3G connection
2. App loads critical CSS first
3. Content appears within 2 seconds
4. Skeleton screens show while loading
5. Images lazy-load
6. Interactive elements work before images loaded
7. Offline message if connection fails
8. Cached data available
```

## Technical Requirements

### Viewport Configuration

```html
<!-- app/layout.tsx -->
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=5, user-scalable=yes" />

<!-- Key properties:
- width=device-width: Match device width
- initial-scale=1: No initial zoom
- maximum-scale=5: Allow zoom up to 5x (accessibility)
- user-scalable=yes: Enable pinch-zoom (accessibility)
-->

<!-- NEVER use user-scalable=no (accessibility violation) -->
```

### Touch Target Sizing

```css
/* Design system: Touch targets */
:root {
  --touch-target-min: 44px;  /* iOS HIG minimum */
  --touch-target-preferred: 48px;  /* Material Design minimum */
  --spacing-touch: 8px;  /* Minimum spacing between targets */
}

/* All interactive elements */
button,
a,
input[type="checkbox"],
input[type="radio"],
select {
  min-height: var(--touch-target-min);
  min-width: var(--touch-target-min);
  touch-action: manipulation;  /* Prevents 300ms click delay */
}

/* Extended tap targets using padding */
.checkbox-label {
  padding: 12px;
  min-height: 48px;
  display: flex;
  align-items: center;
}

/* Button spacing */
.button-group button {
  margin: 4px;  /* 8px total spacing */
}
```

### Responsive Typography

```css
/* Mobile-first typography scale */
:root {
  /* Base: mobile (320px+) */
  --font-size-base: 16px;  /* CRITICAL: Prevents iOS zoom */
  --font-size-sm: 14px;
  --font-size-lg: 18px;
  --font-size-xl: 20px;
  --font-size-2xl: 24px;
  
  --line-height-base: 1.5;
  --line-height-tight: 1.25;
}

/* Scale up for larger screens */
@media (min-width: 768px) {
  :root {
    --font-size-base: 16px;
    --font-size-lg: 20px;
    --font-size-xl: 24px;
    --font-size-2xl: 30px;
  }
}

@media (min-width: 1024px) {
  :root {
    --font-size-base: 18px;
    --font-size-lg: 22px;
    --font-size-xl: 28px;
    --font-size-2xl: 36px;
  }
}

/* Mobile input fix */
input,
textarea,
select {
  font-size: 16px !important;  /* Prevent iOS zoom */
  -webkit-appearance: none;
  border-radius: 0;
}
```

### Responsive Layout Grid

```css
/* Mobile-first grid system */
.container {
  width: 100%;
  padding: 1rem;
  margin: 0 auto;
}

/* Responsive breakpoints */
@media (min-width: 640px) {
  .container {
    max-width: 640px;
  }
}

@media (min-width: 768px) {
  .container {
    max-width: 768px;
    padding: 1.5rem;
  }
}

@media (min-width: 1024px) {
  .container {
    max-width: 1024px;
    padding: 2rem;
  }
}

@media (min-width: 1280px) {
  .container {
    max-width: 1280px;
  }
}

/* Grid for place cards */
.places-grid {
  display: grid;
  gap: 1rem;
  grid-template-columns: 1fr;  /* Mobile: 1 column */
}

@media (min-width: 768px) {
  .places-grid {
    grid-template-columns: repeat(2, 1fr);  /* Tablet: 2 columns */
  }
}

@media (min-width: 1024px) {
  .places-grid {
    grid-template-columns: repeat(3, 1fr);  /* Desktop: 3 columns */
  }
}

@media (min-width: 1536px) {
  .places-grid {
    grid-template-columns: repeat(4, 1fr);  /* Large: 4 columns */
  }
}
```

### Performance Optimization

```typescript
// next.config.js
module.exports = {
  // Image optimization
  images: {
    formats: ['image/webp', 'image/avif'],
    deviceSizes: [320, 420, 768, 1024, 1200],
    imageSizes: [16, 32, 48, 64, 96],
  },
  
  // Compression
  compress: true,
  
  // React optimizations
  reactStrictMode: true,
  swcMinify: true,
  
  // Output optimization
  experimental: {
    optimizeCss: true,
  }
};
```

### iOS Safari-Specific Fixes

```css
/* iOS Safari safe areas (notch, home indicator) */
.page-container {
  padding-top: env(safe-area-inset-top);
  padding-bottom: env(safe-area-inset-bottom);
  padding-left: env(safe-area-inset-left);
  padding-right: env(safe-area-inset-right);
}

/* iOS Safari: 100vh includes browser chrome */
.full-height {
  height: 100vh;
  height: -webkit-fill-available;
}

/* iOS: Fix input zoom on focus */
input,
select,
textarea {
  font-size: 16px;  /* Minimum to prevent zoom */
}

/* iOS: Disable tap highlight */
* {
  -webkit-tap-highlight-color: transparent;
}

/* iOS: Smooth scrolling */
.scrollable {
  -webkit-overflow-scrolling: touch;
}

/* iOS: Fix position fixed */
.fixed-header {
  position: fixed;
  transform: translate3d(0, 0, 0);  /* Forces GPU acceleration */
  -webkit-transform: translate3d(0, 0, 0);
}
```

### Progressive Web App (PWA) Manifest

```json
// public/manifest.json
{
  "name": "EatWhatLeh",
  "short_name": "EatWhatLeh",
  "description": "Random meal picker and place manager",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#3b82f6",
  "orientation": "portrait",
  "icons": [
    {
      "src": "/icon-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any maskable"
    },
    {
      "src": "/icon-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any maskable"
    }
  ]
}
```

```html
<!-- app/layout.tsx -->
<head>
  <!-- PWA Meta Tags -->
  <link rel="manifest" href="/manifest.json" />
  <meta name="theme-color" content="#3b82f6" />
  
  <!-- iOS PWA -->
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="default" />
  <meta name="apple-mobile-web-app-title" content="EatWhatLeh" />
  <link rel="apple-touch-icon" href="/icon-180.png" />
  
  <!-- Android PWA -->
  <meta name="mobile-web-app-capable" content="yes" />
</head>
```

### Geolocation Mobile Optimization

```typescript
// lib/geolocation.ts
// Mobile-optimized geolocation settings
export function getCurrentLocation(): Promise<UserLocation> {
  return new Promise((resolve, reject) => {
    navigator.geolocation.getCurrentPosition(
      resolve,
      reject,
      {
        enableHighAccuracy: true,   // Use GPS (more accurate on mobile)
        timeout: 10000,             // 10 seconds
        maximumAge: 300000          // Cache 5 minutes (battery-friendly)
      }
    );
  });
}

// Mobile: Watch position for continuous updates
export function watchLocationMobile(
  onUpdate: (position: Position) => void
): number {
  return navigator.geolocation.watchPosition(
    onUpdate,
    (error) => console.error('Location error:', error),
    {
      enableHighAccuracy: true,
      maximumAge: 60000,  // 1 minute cache
      timeout: 10000
    }
  );
}
```

## UI Components

### Mobile-Optimized Button

```tsx
// components/MobileButton.tsx
interface MobileButtonProps {
  children: React.ReactNode;
  onClick: () => void;
  variant?: 'primary' | 'secondary';
  fullWidth?: boolean;
  loading?: boolean;
}

export function MobileButton({ 
  children, 
  onClick, 
  variant = 'primary',
  fullWidth = false,
  loading = false
}: MobileButtonProps) {
  return (
    <button
      onClick={onClick}
      disabled={loading}
      className={`
        mobile-button
        ${fullWidth ? 'w-full' : ''}
        ${variant === 'primary' ? 'bg-blue-500 text-white' : 'bg-white border'}
        px-6 py-4
        min-h-[48px]
        text-base font-semibold
        rounded-lg
        active:scale-95
        transition-transform
        disabled:opacity-50
        touch-manipulation
      `}
      style={{ touchAction: 'manipulation' }}
    >
      {loading ? 'Loading...' : children}
    </button>
  );
}
```

### Touch-Optimized Checkbox

```tsx
// components/TouchCheckbox.tsx
interface TouchCheckboxProps {
  label: string;
  checked: boolean;
  onChange: (checked: boolean) => void;
  icon?: string;
}

export function TouchCheckbox({ label, checked, onChange, icon }: TouchCheckboxProps) {
  return (
    <label className="touch-checkbox flex items-center p-3 min-h-[48px] border rounded-lg cursor-pointer active:bg-gray-100 transition-colors">
      <input
        type="checkbox"
        checked={checked}
        onChange={(e) => onChange(e.target.checked)}
        className="w-5 h-5 min-w-[20px] min-h-[20px] mr-3"
        style={{ touchAction: 'manipulation' }}
      />
      {icon && <span className="text-xl mr-2">{icon}</span>}
      <span className="flex-1 text-base">{label}</span>
    </label>
  );
}
```

### Responsive Card

```tsx
// components/ResponsiveCard.tsx
export function ResponsiveCard({ children }: { children: React.ReactNode }) {
  return (
    <div className="responsive-card border rounded-lg p-4 md:p-6 hover:shadow-md transition-shadow">
      {children}
    </div>
  );
}

// Usage in place cards
<ResponsiveCard>
  <div className="flex flex-col md:flex-row gap-4">
    <div className="flex-1">
      <h3 className="text-xl md:text-2xl font-bold">{place.name}</h3>
      <p className="text-sm md:text-base text-gray-600">{place.address}</p>
    </div>
    <div className="flex flex-col gap-2 md:items-end">
      <PriceBadge level={place.price_level} />
      <DistanceBadge distance={place.distance_km} />
    </div>
  </div>
</ResponsiveCard>
```

### Bottom Sheet Modal (Mobile Pattern)

```tsx
// components/BottomSheet.tsx
import { useEffect } from 'react';

interface BottomSheetProps {
  isOpen: boolean;
  onClose: () => void;
  children: React.ReactNode;
}

export function BottomSheet({ isOpen, onClose, children }: BottomSheetProps) {
  useEffect(() => {
    if (isOpen) {
      document.body.style.overflow = 'hidden';
    } else {
      document.body.style.overflow = '';
    }
    return () => {
      document.body.style.overflow = '';
    };
  }, [isOpen]);

  if (!isOpen) return null;

  return (
    <>
      {/* Backdrop */}
      <div 
        className="fixed inset-0 bg-black/50 z-40 md:hidden"
        onClick={onClose}
      />
      
      {/* Desktop: centered modal */}
      <div className="hidden md:flex fixed inset-0 items-center justify-center z-50">
        <div className="bg-white dark:bg-gray-800 rounded-lg p-6 max-w-2xl w-full mx-4">
          {children}
        </div>
      </div>
      
      {/* Mobile: bottom sheet */}
      <div className="md:hidden fixed inset-x-0 bottom-0 z-50 bg-white dark:bg-gray-800 rounded-t-2xl shadow-2xl animate-slide-up">
        {/* Handle */}
        <div className="flex justify-center pt-3 pb-2">
          <div className="w-12 h-1 bg-gray-300 rounded-full" />
        </div>
        
        {/* Content */}
        <div className="max-h-[85vh] overflow-y-auto p-4 pb-8">
          {children}
        </div>
      </div>
    </>
  );
}

// Animation
@keyframes slide-up {
  from {
    transform: translateY(100%);
  }
  to {
    transform: translateY(0);
  }
}

.animate-slide-up {
  animation: slide-up 0.3s ease-out;
}
```

## Edge Cases

### 1. Very Small Screens (320px)
**Scenario:** iPhone SE, older Android phones
**Handling:**
- Single column layout
- Full-width buttons
- Stacked filters
- Smaller text allowed (but ≥14px)
- Scrollable content

### 2. Very Large Screens (4K Desktop)
**Scenario:** 2560px+ displays
**Handling:**
- Max container width (1280px)
- Centered content
- More columns in grid (4-5)
- Optimized images
- No pixelation

### 3. Landscape Orientation Mobile
**Scenario:** Phone rotated to landscape
**Handling:**
- Adapt layout to wider viewport
- Reduce vertical padding
- Two-column layout if space allows
- Sticky headers remain functional
- Input fields full width

### 4. Slow 3G Network
**Scenario:** User on slow mobile connection
**Handling:**
- Show loading skeleton
- Load critical content first
- Defer images
- Timeout after 10s with retry
- Cache aggressively

### 5. iOS Keyboard Open
**Scenario:** Keyboard covers half the screen
**Handling:**
- Viewport resizes automatically
- Form scrolls to focused input
- Submit button visible
- No fixed elements overlap keyboard
- Safe area respected

### 6. Android Notch/Cutout
**Scenario:** Phones with notch display cutout
**Handling:**
- Use safe-area-inset CSS
- Content avoids notch area
- Status bar transparent
- Full-screen experience
- Test on multiple devices

### 7. Zoomed Accessibility Mode
**Scenario:** User has increased OS font size
**Handling:**
- Respect user font size preferences
- Layout doesn't break
- Scrollable overflow
- Touch targets still adequate
- No fixed pixel heights

### 8. Low Battery Mode (iOS)
**Scenario:** iPhone in low power mode
**Handling:**
- Reduce animation
- Less frequent GPS updates
- Cached data prioritized
- No auto-refresh
- Battery-conscious design

### 9. Split Screen (iPad)
**Scenario:** App in split-view multitasking
**Handling:**
- Adapt to narrower viewport
- Switch to mobile layout if <768px
- Responsive breakpoints trigger
- No horizontal scroll
- Usable in half screen

### 10. Offline Mode
**Scenario:** No network connectivity
**Handling:**
- Show offline indicator
- Cached places still viewable
- Forms queue for later sync (future)
- Clear error messages
- Graceful degradation

## Acceptance Criteria

### Touch Target Requirements
- [ ] All buttons ≥44x44px (iOS) or ≥48x48px (Android)
- [ ] Spacing between targets ≥8px
- [ ] Checkboxes + labels ≥48x48px total
- [ ] Links ≥44x44px tap area
- [ ] No accidental taps

### Responsive Layout Requirements
- [ ] Works at 320px (iPhone SE)
- [ ] Works at 768px (iPad portrait)
- [ ] Works at 1920px (desktop)
- [ ] Works at 3840px (4K)
- [ ] No horizontal scroll at any breakpoint
- [ ] Images responsive
- [ ] Text readable without zoom

### Typography Requirements
- [ ] Base input font-size ≥16px (iOS zoom prevention)
- [ ] Body text ≥14px
- [ ] Line height ≥1.5 for readability
- [ ] Sufficient contrast (WCAG AA)
- [ ] Scalable with OS font size settings

### Performance Requirements
- [ ] First Contentful Paint <1.5s on 4G
- [ ] Time to Interactive <3s on 4G
- [ ] Lighthouse mobile score >90
- [ ] No layout shifts (CLS <0.1)
- [ ] Smooth 60fps animations

### iOS Safari Requirements
- [ ] No input zoom on focus (16px font)
- [ ] Safe areas respected (notch, home indicator)
- [ ] 100vh handled correctly
- [ ] Touch gestures work
- [ ] Add to Home Screen works
- [ ] WebAuthn works (passkeys)

### Android Chrome Requirements
- [ ] Touch targets meet Material Design (48px)
- [ ] Status bar theming
- [ ] Install prompt appears
- [ ] Back button behavior correct
- [ ] WebAuthn works (biometrics)

### PWA Requirements
- [ ] Manifest.json valid
- [ ] Icons at all required sizes
- [ ] Installable prompt appears
- [ ] Works in standalone mode
- [ ] Theme color applied
- [ ] Splash screen displays

## Testing Requirements

### Manual Testing (Devices)

```yaml
Required Test Devices:
  iOS:
    - iPhone SE (320px, smallest iOS device)
    - iPhone 13/14 (390px, standard)
    - iPad Air (820px, tablet)
  Android:
    - Pixel 5 (393px, standard Android)
    - Samsung Galaxy (various sizes)
  Desktop:
    - Chrome (1920x1080)
    - Safari (macOS)
    - Firefox
```

### Playwright Mobile Tests

```typescript
// playwright.config.ts
export default defineConfig({
  projects: [
    {
      name: 'chrome-mobile',
      use: { ...devices['Pixel 5'] }
    },
    {
      name: 'safari-mobile',
      use: { ...devices['iPhone 13'] }
    },
    {
      name: 'tablet',
      use: { ...devices['iPad Air'] }
    }
  ]
});

// tests/12-mobile-optimization.spec.ts
test.describe('Mobile Optimization', () => {
  test('touch targets adequate on mobile', async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 667 });
    
    const button = page.locator('button:has-text("Add Place")');
    const box = await button.boundingBox();
    
    expect(box?.width).toBeGreaterThanOrEqual(44);
    expect(box?.height).toBeGreaterThanOrEqual(44);
  });

  test('no horizontal scroll on small screens', async ({ page }) => {
    await page.setViewportSize({ width: 320, height: 568 });
    
    const scrollWidth = await page.evaluate(() => document.body.scrollWidth);
    const clientWidth = await page.evaluate(() => document.body.clientWidth);
    
    expect(scrollWidth).toBeLessThanOrEqual(clientWidth + 1);  // +1 for rounding
  });

  test('input font size prevents iOS zoom', async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 667 });
    
    const input = page.locator('input[name="name"]');
    const fontSize = await input.evaluate(el => 
      window.getComputedStyle(el).fontSize
    );
    
    expect(parseInt(fontSize)).toBeGreaterThanOrEqual(16);
  });

  test('layout adapts to landscape', async ({ page }) => {
    await page.setViewportSize({ width: 667, height: 375 });  // Landscape
    
    // Content should still be visible and usable
    await expect(page.locator('h1')).toBeVisible();
  });
});
```

### Lighthouse CI Integration

```yaml
# .github/workflows/lighthouse.yml
name: Lighthouse CI
on: [push, pull_request]
jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run Lighthouse
        uses: treosh/lighthouse-ci-action@v9
        with:
          urls: |
            http://localhost:3000
          budgetPath: './lighthouse-budget.json'
          temporaryPublicStorage: true
```

```json
// lighthouse-budget.json
{
  "mobile": {
    "performance": 90,
    "accessibility": 95,
    "best-practices": 90,
    "seo": 90
  }
}
```

## Out of Scope

1. **Native Mobile App** - PWA only, no iOS/Android native apps
2. **Offline-First Architecture** - Requires connectivity for most features
3. **App Store Distribution** - Web-based, no app store submission
4. **Push Notifications** - No native notifications (browser notifications future)
5. **Biometric API Beyond WebAuthn** - No custom fingerprint/faceID implementations
6. **NFC/Bluetooth** - No hardware integration beyond GPS
7. **Mobile-Specific Gestures** - Basic touch only, no advanced swipes
8. **AR Features** - No augmented reality for place discovery

## Success Metrics

### Performance Metrics
- [ ] Mobile Lighthouse score >90
- [ ] First Contentful Paint <1.5s on 4G
- [ ] Time to Interactive <3s
- [ ] Cumulative Layout Shift <0.1

### Usability Metrics
- [ ] 90%+ mobile users complete tasks without issues
- [ ] < 5% accidental tap error rate
- [ ] 85%+ find tap targets adequate
- [ ] 80%+ mobile users prefer app to desktop

### Adoption Metrics
- [ ] 70%+ of usage from mobile devices
- [ ] 30%+ install as PWA
- [ ] iOS Safari 40% of mobile traffic
- [ ] Chrome Mobile 50% of mobile traffic

### Technical Metrics
- [ ] 0% reports of zoom issues (16px font)
- [ ] 0% horizontal scroll complaints
- [ ] 95%+ touch targets meet size requirements
- [ ] Battery impact minimal (<5% per hour active use)

---

**Version:** 1.0
**Last Updated:** February 9, 2026
**Dependencies:** All UI components, Browser APIs, Next.js App Router
**Related PRPs:** All PRPs (cross-cutting concern for entire app)
