# PRP-07: Distance Calculation

## Feature Overview

Distance Calculation provides real-time GPS-based proximity measurements between the user's current location and saved eating places. It uses the Haversine formula for accurate earth-surface distance calculation and categorizes results into Near (<2km), Medium (2-5km), and Far (>5km) for easy filtering. This is a privacy-first feature that never stores user location permanently.

**Key Capabilities:**
- Browser Geolocation API for user coordinates
- Haversine formula for spherical earth distance
- Real-time distance badges on place cards
- Distance-based filtering in random picker
- Privacy-first architecture (no location storage)
- Visual indicators with color coding
- Mobile-optimized GPS accuracy
- Support for manual coordinate entry

## User Stories

### Primary Users
1. **On-the-Go Diner** - Someone looking for nearby food options
2. **Distance-Conscious Group** - Friends wanting to walk to lunch
3. **Road Trip Planner** - User exploring places along a route
4. **Local Explorer** - Person discovering neighborhood eateries

### User Stories

**As an on-the-go diner**, I want to:
- See which places are walkable (<2km)
- Sort results by closest first
- Filter out distant places when I'm in a hurry
- Get accurate distances using GPS

**As a distance-conscious group**, we want to:
- Find places within walking distance
- Know travel time estimates
- Avoid long drives for casual meals
- See real-time distances as we move

**As a road trip planner**, I want to:
- Check distances to places along my route
- Find food stops within specific ranges
- Update distances as I change location
- Plan meal breaks efficiently

**As a local explorer**, I want to:
- Discover hidden gems in my neighborhood
- See how far I've walked to find new places
- Build a collection of nearby favorites
- Explore systematically by distance zones

## User Flow

### Initial Location Setup

```
1. User opens EatWhatLeh app
2. App detects user hasn't granted location permission
3. Info banner shows: "Enable location to see distances"
4. User adds first place with coordinates
5. Place card shows: "Enable location for distance"
6. User clicks "Enable" or distance filter
7. Browser prompts: "EatWhatLeh wants to know your location"
8. User clicks "Allow"
9. App receives coordinates: { lat: 1.3521, lng: 103.8198 }
10. All place cards update showing distances:
    - "0.8km away" (green badge)
    - "3.2km away" (yellow badge)
    - "7.5km away" (red badge)
11. Distance filter becomes available
```

### Using Distance Filter

```
1. User opens main page with location enabled
2. User sees 25 places total
3. User wants nearby lunch options
4. Checks "Near" filter (<2km)
5. Places without coordinates excluded automatically
6. Counter updates: "8 places match" (only near places)
7. Map markers show: 🚶 Near badge
8. User clicks "Pick for Me!"
9. Random selection from 8 nearby places
10. Result card prominently shows: "1.3km away"
```

### Adding Place with Coordinates

```
Method 1: Google Maps Integration
1. Click "Search Nearby" button
2. GPS location used automatically for search
3. Select place from results
4. Coordinates auto-populated
5. Save place
6. Distance calculated immediately

Method 2: Manual Entry
1. Open Google Maps in separate browser
2. Search for place
3. Right-click location → "What's here?"
4. Copy lat/lng: 1.3048, 103.8318
5. Return to EatWhatLeh
6. Paste into place form
7. Save
8. Distance updates on place card
```

### Location Permission Denied

```
1. User denies location access
2. App stores denial state in session
3. Distance features disabled:
   - Distance badges show: "--"
   - Distance filter grayed out with tooltip
   - "Pick for Me!" still works (no distance filter)
4. Info banner: "Enable location in browser settings..."
5. Link to browser help article
6. Re-prompt button available
7. User can re-enable anytime in settings
```

### Moving Locations (Dynamic Update)

```
1. User at office: Location A (1.3521, 103.8198)
2. Places show distances from Location A
3. User moves to mall: Location B (1.3048, 103.8318)
4. App detects location change (100m+ threshold)
5. Recalculates all distances automatically
6. Place card updates:
   - Was: "2.4km away"
   - Now: "0.6km away" (Near)
7. Filtered lists update automatically
8. No manual refresh needed
```

## Technical Requirements

### Haversine Formula Implementation

```typescript
// lib/distance.ts
/**
 * Calculate distance between two points on Earth using Haversine formula
 * Returns distance in kilometers
 */
export function calculateHaversineDistance(
  lat1: number,
  lng1: number,
  lat2: number,
  lng2: number
): number {
  const R = 6371; // Earth's radius in kilometers
  
  // Convert degrees to radians
  const toRad = (degrees: number) => degrees * (Math.PI / 180);
  
  const dLat = toRad(lat2 - lat1);
  const dLng = toRad(lng2 - lng1);
  
  const a = 
    Math.sin(dLat / 2) * Math.sin(dLat / 2) +
    Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) *
    Math.sin(dLng / 2) * Math.sin(dLng / 2);
  
  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
  
  const distance = R * c;
  
  return parseFloat(distance.toFixed(2)); // Round to 2 decimals
}

/**
 * Categorize distance into Near/Medium/Far
 */
export function categorizeDistance(distanceKm: number): 'near' | 'medium' | 'far' {
  if (distanceKm < 2) return 'near';
  if (distanceKm <= 5) return 'medium';
  return 'far';
}

/**
 * Estimate travel time based on distance
 */
export function estimateTravelTime(distanceKm: number): string {
  if (distanceKm < 2) {
    const walkMinutes = Math.ceil(distanceKm * 12); // 12 min per km walking
    return `${walkMinutes} min walk`;
  } else if (distanceKm <= 5) {
    const driveMinutes = Math.ceil(distanceKm * 3); // 3 min per km driving
    return `${driveMinutes} min drive`;
  } else {
    const driveMinutes = Math.ceil(distanceKm * 3);
    return `${driveMinutes}+ min drive`;
  }
}

/**
 * Get distance badge configuration
 */
export function getDistanceBadge(distanceKm: number) {
  const category = categorizeDistance(distanceKm);
  
  const badges = {
    near: {
      color: 'green',
      icon: '🚶',
      bgClass: 'bg-green-100 dark:bg-green-900/20',
      textClass: 'text-green-800 dark:text-green-200',
      label: 'Near'
    },
    medium: {
      color: 'yellow',
      icon: '🚗',
      bgClass: 'bg-yellow-100 dark:bg-yellow-900/20',
      textClass: 'text-yellow-800 dark:text-yellow-200',
      label: 'Medium'
    },
    far: {
      color: 'red',
      icon: '🚕',
      bgClass: 'bg-red-100 dark:bg-red-900/20',
      textClass: 'text-red-800 dark:text-red-200',
      label: 'Far'
    }
  };
  
  return badges[category];
}
```

### Browser Geolocation API Integration

```typescript
// lib/geolocation.ts
export interface UserLocation {
  latitude: number;
  longitude: number;
  accuracy: number;
  timestamp: number;
}

export interface GeolocationError {
  code: number;
  message: string;
}

/**
 * Request user's current location
 * Returns promise that resolves with coordinates or rejects with error
 */
export function getCurrentLocation(): Promise<UserLocation> {
  return new Promise((resolve, reject) => {
    if (!navigator.geolocation) {
      reject({
        code: 0,
        message: 'Geolocation not supported by browser'
      });
      return;
    }

    navigator.geolocation.getCurrentPosition(
      (position) => {
        resolve({
          latitude: position.coords.latitude,
          longitude: position.coords.longitude,
          accuracy: position.coords.accuracy,
          timestamp: position.timestamp
        });
      },
      (error) => {
        reject({
          code: error.code,
          message: getGeolocationErrorMessage(error.code)
        });
      },
      {
        enableHighAccuracy: true,   // Use GPS for accuracy
        timeout: 10000,             // 10 second timeout
        maximumAge: 300000          // Cache for 5 minutes
      }
    );
  });
}

/**
 * Watch user's location for continuous updates
 * Returns watchId for cleanup
 */
export function watchLocation(
  onSuccess: (location: UserLocation) => void,
  onError: (error: GeolocationError) => void
): number {
  if (!navigator.geolocation) {
    onError({
      code: 0,
      message: 'Geolocation not supported'
    });
    return -1;
  }

  return navigator.geolocation.watchPosition(
    (position) => {
      onSuccess({
        latitude: position.coords.latitude,
        longitude: position.coords.longitude,
        accuracy: position.coords.accuracy,
        timestamp: position.timestamp
      });
    },
    (error) => {
      onError({
        code: error.code,
        message: getGeolocationErrorMessage(error.code)
      });
    },
    {
      enableHighAccuracy: true,
      timeout: 10000,
      maximumAge: 60000  // Update every minute if location changes
    }
  );
}

/**
 * Stop watching location
 */
export function stopWatchingLocation(watchId: number): void {
  if (watchId >= 0) {
    navigator.geolocation.clearWatch(watchId);
  }
}

/**
 * Convert geolocation error codes to user-friendly messages
 */
function getGeolocationErrorMessage(code: number): string {
  switch (code) {
    case 1: // PERMISSION_DENIED
      return 'Location access denied. Enable in browser settings.';
    case 2: // POSITION_UNAVAILABLE
      return 'Unable to determine location. Check GPS/WiFi.';
    case 3: // TIMEOUT
      return 'Location request timed out. Try again.';
    default:
      return 'Unknown geolocation error.';
  }
}
```

### TypeScript Types

```typescript
// lib/db.ts
export interface PlaceWithDistance extends Place {
  distance_km?: number;
  distance_category?: 'near' | 'medium' | 'far';
  travel_time?: string;
}

export interface DistanceCalculationInput {
  place_lat: number;
  place_lng: number;
  user_lat: number;
  user_lng: number;
}

// Client component state
interface LocationState {
  userLocation: UserLocation | null;
  permissionState: 'prompt' | 'granted' | 'denied';
  watchId: number | null;
  isLoading: boolean;
  error: string | null;
}
```

### Database Schema

```sql
-- No changes to schema needed
-- Distance calculated at runtime, never stored
-- Existing fields used:
CREATE TABLE IF NOT EXISTS places (
  -- ... other fields
  lat REAL,               -- Place latitude (nullable)
  lng REAL,               -- Place longitude (nullable)
  -- ...
);

-- Note: User location NEVER stored in database
```

### Client-Side Distance Management

```typescript
// app/page.tsx
import { useState, useEffect } from 'react';
import { getCurrentLocation, watchLocation, stopWatchingLocation } from '@/lib/geolocation';
import { calculateHaversineDistance, categorizeDistance, getDistanceBadge } from '@/lib/distance';

const [locationState, setLocationState] = useState<LocationState>({
  userLocation: null,
  permissionState: 'prompt',
  watchId: null,
  isLoading: false,
  error: null
});

// Request location on component mount (if previously granted)
useEffect(() => {
  const checkPermission = async () => {
    try {
      const permission = await navigator.permissions.query({ name: 'geolocation' });
      setLocationState(prev => ({ ...prev, permissionState: permission.state as any }));
      
      if (permission.state === 'granted') {
        requestLocation();
      }
    } catch (err) {
      console.log('Permission API not supported');
    }
  };
  
  checkPermission();
}, []);

// Request user location
const requestLocation = async () => {
  setLocationState(prev => ({ ...prev, isLoading: true, error: null }));
  
  try {
    const location = await getCurrentLocation();
    setLocationState(prev => ({
      ...prev,
      userLocation: location,
      permissionState: 'granted',
      isLoading: false
    }));
    
    // Start watching for location changes
    const watchId = watchLocation(
      (newLocation) => {
        setLocationState(prev => ({ ...prev, userLocation: newLocation }));
      },
      (error) => {
        console.error('Location watch error:', error);
      }
    );
    
    setLocationState(prev => ({ ...prev, watchId }));
  } catch (error: any) {
    setLocationState(prev => ({
      ...prev,
      permissionState: 'denied',
      isLoading: false,
      error: error.message
    }));
  }
};

// Cleanup on unmount
useEffect(() => {
  return () => {
    if (locationState.watchId !== null) {
      stopWatchingLocation(locationState.watchId);
    }
  };
}, [locationState.watchId]);

// Calculate distances for all places
const placesWithDistance = useMemo(() => {
  if (!locationState.userLocation) return places;
  
  return places.map(place => {
    if (!place.lat || !place.lng) return place;
    
    const distance_km = calculateHaversineDistance(
      locationState.userLocation!.latitude,
      locationState.userLocation!.longitude,
      place.lat,
      place.lng
    );
    
    return {
      ...place,
      distance_km,
      distance_category: categorizeDistance(distance_km),
      travel_time: estimateTravelTime(distance_km)
    };
  });
}, [places, locationState.userLocation]);
```

## UI Components

### Distance Badge Component

```tsx
// components/DistanceBadge.tsx
interface DistanceBadgeProps {
  distanceKm: number;
  showTravelTime?: boolean;
}

export function DistanceBadge({ distanceKm, showTravelTime = false }: DistanceBadgeProps) {
  const badge = getDistanceBadge(distanceKm);
  const travelTime = showTravelTime ? estimateTravelTime(distanceKm) : null;
  
  return (
    <span className={`inline-flex items-center px-3 py-1 rounded-full text-sm font-medium ${badge.bgClass} ${badge.textClass}`}>
      <span className="mr-1">{badge.icon}</span>
      <span>{distanceKm.toFixed(1)}km</span>
      {travelTime && (
        <span className="ml-2 text-xs opacity-80">• {travelTime}</span>
      )}
    </span>
  );
}
```

### Location Permission Banner

```tsx
// components/LocationBanner.tsx
interface LocationBannerProps {
  permissionState: 'prompt' | 'granted' | 'denied';
  onRequestLocation: () => void;
}

export function LocationBanner({ permissionState, onRequestLocation }: LocationBannerProps) {
  if (permissionState === 'granted') return null;
  
  return (
    <div className="location-banner bg-blue-50 dark:bg-blue-900/20 border border-blue-200 dark:border-blue-800 rounded-lg p-4 mb-4">
      <div className="flex items-start space-x-3">
        <span className="text-2xl">📍</span>
        <div className="flex-1">
          <h3 className="font-semibold text-blue-900 dark:text-blue-100">
            Enable Location for Distance Features
          </h3>
          <p className="text-sm text-blue-700 dark:text-blue-300 mt-1">
            See how far places are from you and filter by distance (Near/Medium/Far).
            Your location is never stored permanently.
          </p>
          <button
            onClick={onRequestLocation}
            className="mt-3 px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600 text-sm font-medium"
          >
            Enable Location
          </button>
        </div>
      </div>
    </div>
  );
}
```

### Place Card with Distance

```tsx
// Place card showing distance
<div className="place-card border rounded-lg p-4 mb-3">
  <div className="flex justify-between items-start">
    <div className="flex-1">
      <h3 className="text-xl font-bold">{place.name}</h3>
      <p className="text-gray-600 dark:text-gray-400">{place.address}</p>
    </div>
    {place.distance_km && (
      <DistanceBadge distanceKm={place.distance_km} showTravelTime />
    )}
    {!place.lat && (
      <span className="text-gray-400 text-sm">No coordinates</span>
    )}
  </div>
  
  {/* Rest of place card content */}
</div>
```

### Mobile Optimization

```css
/* Distance badge optimized for mobile */
.distance-badge {
  font-size: 0.875rem;
  padding: 0.5rem 0.75rem;
  white-space: nowrap;
}

/* Larger tap target for location button */
.location-banner button {
  min-height: 44px;
  min-width: 120px;
  touch-action: manipulation;
}

/* Mobile: stack badge below title on small screens */
@media (max-width: 480px) {
  .place-card .flex {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .distance-badge {
    margin-top: 0.5rem;
  }
}
```

## Edge Cases

### 1. Location Permission Denied
**Scenario:** User denies geolocation access
**Handling:**
- Store denial state in component
- Disable distance filter
- Show informative banner with re-request option
- All other features remain functional
- Provide link to browser settings help

### 2. Places Without Coordinates
**Scenario:** Some places lack lat/lng
**Handling:**
- Show "No coordinates" placeholder instead of distance
- Exclude from distance filter results
- Allow editing to add coordinates later
- Google Maps integration to backfill coordinates

### 3. Geolocation Timeout
**Scenario:** GPS signal acquisition takes too long
**Handling:**
- Show loading spinner for up to 10 seconds
- After timeout, show error: "Unable to get location"
- Offer retry button
- Fall back to IP-based location (less accurate, optional)

### 4. High Inaccuracy
**Scenario:** GPS reports accuracy > 500m
**Handling:**
- Display distance with warning icon
- Tooltip: "Low accuracy - distances may be approximate"
- Continue functioning normally
- Suggest moving to better signal area

### 5. User Moves Significantly
**Scenario:** Location changes by > 100m
**Handling:**
- Automatic recalculation of all distances
- Smooth transition of badge colors
- Update filtered results if distance filter active
- No unnecessary re-renders for small movements (<100m)

### 6. Indoor/Underground Location
**Scenario:** User in basement, GPS unavailable
**Handling:**
- Fallback to WiFi/cell tower triangulation
- Accept lower accuracy for indoor use
- Show last known location with timestamp
- Warning: "Using last known location (5 min ago)"

### 7. Browser Doesn't Support Geolocation
**Scenario:** Old browser without Geolocation API
**Handling:**
- Detect `!navigator.geolocation`
- Hide distance features entirely
- Show polite message: "Upgrade browser for distance features"
- App remains fully functional otherwise

### 8. User at Airport/Mall (Multi-Level)
**Scenario:** GPS shows floor below/above
**Handling:**
- Accept GPS limitations
- Distance calculations still useful for general proximity
- Note in help: "Distances are straight-line, not walking routes"

### 9. Rapid Filter Toggling
**Scenario:** User toggles distance filter on/off quickly
**Handling:**
- Debounce recalculations (500ms)
- Cancel in-flight calculations
- Use cached distances when possible
- Smooth transitions prevent jarring updates

### 10. All Places Missing Coordinates
**Scenario:** User has 50 places, none with lat/lng
**Handling:**
- Distance filter shows: "No places have coordinates"
- Prominent call-to-action: "Add Google Maps Integration"
- Button to bulk edit places
- Help article link on adding coordinates

## Acceptance Criteria

### Functional Requirements
- [ ] Haversine formula calculates accurate distances
- [ ] Near: < 2km, Medium: 2-5km, Far: > 5km categories
- [ ] Distance badges show on all place cards with coordinates
- [ ] Distance filter works in random picker
- [ ] User location never stored in database
- [ ] Location permission state persisted in session
- [ ] Distances update when user moves > 100m
- [ ] Places without coordinates excluded from distance filter

### UI/UX Requirements
- [ ] Location permission banner clear and non-intrusive
- [ ] Distance badges color-coded (green/yellow/red)
- [ ] Travel time estimates displayed optionally
- [ ] Loading state shown during GPS acquisition
- [ ] Error messages user-friendly and actionable
- [ ] Retry button available after errors
- [ ] Mobile: badges readable and properly sized

### Performance Requirements
- [ ] Distance calculation < 50ms for 100 places
- [ ] Location acquisition < 10 seconds
- [ ] No UI freezing during batch calculations
- [ ] Efficient memoization prevents unnecessary recalcs
- [ ] Smooth animations when distances update

### Accuracy Requirements
- [ ] Distances accurate to 2 decimal places (0.01km = 10m)
- [ ] Haversine formula verified against known distances
- [ ] GPS accuracy < 100m on mobile in open areas
- [ ] Distance categories correctly assigned
- [ ] No rounding errors in calculations

### Privacy Requirements
- [ ] User location NEVER written to database
- [ ] Location only stored in component state
- [ ] State cleared on logout/page close
- [ ] No location sent to third parties (except Google Maps API)
- [ ] Privacy policy mentions location usage

### Accessibility Requirements
- [ ] Screen readers announce distance changes
- [ ] Location permission prompts accessible
- [ ] Keyboard navigation for enable button
- [ ] Color-blind friendly badge system
- [ ] Alt text for distance icons

## Testing Requirements

### Unit Tests (Vitest)

```typescript
// lib/distance.test.ts
describe('calculateHaversineDistance', () => {
  test('calculates distance between Singapore locations', () => {
    // Marina Bay to Orchard Road
    const distance = calculateHaversineDistance(
      1.2830, 103.8607,  // Marina Bay
      1.3048, 103.8318   // Orchard
    );
    expect(distance).toBeCloseTo(3.44, 1); // ~3.44km
  });

  test('returns 0 for same location', () => {
    const distance = calculateHaversineDistance(1.3, 103.8, 1.3, 103.8);
    expect(distance).toBe(0);
  });

  test('handles negative coordinates', () => {
    const distance = calculateHaversineDistance(
      -33.8688, 151.2093,  // Sydney
      51.5074, -0.1278     // London
    );
    expect(distance).toBeGreaterThan(17000); // >17,000km
  });

  test('rounds to 2 decimal places', () => {
    const distance = calculateHaversineDistance(1.3, 103.8, 1.31, 103.81);
    expect(distance.toString()).toMatch(/^\d+\.\d{2}$/);
  });
});

describe('categorizeDistance', () => {
  test('categorizes < 2km as near', () => {
    expect(categorizeDistance(0.5)).toBe('near');
    expect(categorizeDistance(1.9)).toBe('near');
  });

  test('categorizes 2-5km as medium', () => {
    expect(categorizeDistance(2.0)).toBe('medium');
    expect(categorizeDistance(3.5)).toBe('medium');
    expect(categorizeDistance(5.0)).toBe('medium');
  });

  test('categorizes > 5km as far', () => {
    expect(categorizeDistance(5.1)).toBe('far');
    expect(categorizeDistance(100)).toBe('far');
  });
});

describe('estimateTravelTime', () => {
  test('estimates walking time for < 2km', () => {
    expect(estimateTravelTime(1.0)).toBe('12 min walk');
    expect(estimateTravelTime(1.5)).toBe('18 min walk');
  });

  test('estimates driving time for 2-5km', () => {
    expect(estimateTravelTime(3.0)).toBe('9 min drive');
  });

  test('estimates driving time for > 5km', () => {
    expect(estimateTravelTime(10.0)).toContain('min drive');
  });
});
```

### E2E Tests (Playwright)

```typescript
// tests/07-distance-calculation.spec.ts
import { test, expect } from '@playwright/test';
import { authenticate, createPlace } from './helpers';

test.describe('Distance Calculation', () => {
  test.beforeEach(async ({ page, context }) => {
    await authenticate(page);
    await context.grantPermissions(['geolocation']);
    await context.setGeolocation({ 
      latitude: 1.3521, 
      longitude: 103.8198 
    });
  });

  test('shows distance badge on place with coordinates', async ({ page }) => {
    await createPlace(page, {
      name: 'Nearby Place',
      lat: 1.3525,
      lng: 103.8200
    });
    
    await expect(page.locator('text=/\\d+\\.\\d+km/i')).toBeVisible();
  });

  test('calculates distance correctly', async ({ page }) => {
    await createPlace(page, {
      name: 'Place',
      lat: 1.3525,  // ~400m from user
      lng: 103.8200
    });
    
    const badge = page.locator('text=/0\\.\\d+km/i');
    await expect(badge).toBeVisible();
  });

  test('shows correct distance category badge', async ({ page }) => {
    await createPlace(page, {
      name: 'Near Place',
      lat: 1.3530,  // ~1km
      lng: 103.8205
    });
    
    const nearBadge = page.locator('.bg-green-100, .bg-green-900\\/20');
    await expect(nearBadge).toBeVisible();
  });

  test('excludes places without coordinates from distance filter', async ({ page }) => {
    await createPlace(page, {
      name: 'With Coords',
      lat: 1.3525,
      lng: 103.8200
    });
    
    await createPlace(page, {
      name: 'Without Coords'
    });
    
    await page.check('input[value="near"]');
    
    await expect(page.locator('text=With Coords')).toBeVisible();
    await expect(page.locator('text=Without Coords')).not.toBeVisible();
  });

  test('shows location permission banner when denied', async ({ page, context }) => {
    await context.clearPermissions();
    await page.reload();
    
    await expect(page.locator('text=Enable Location')).toBeVisible();
  });

  test('updates distances when location changes', async ({ page, context }) => {
    await createPlace(page, {
      name: 'Place',
      lat: 1.3530,
      lng: 103.8205
    });
    
    const initialBadge = await page.locator('text=/\\d+\\.\\d+km/i').textContent();
    
    // Move user location
    await context.setGeolocation({
      latitude: 1.3000,
      longitude: 103.8000
    });
    
    await page.waitForTimeout(500); // Allow for recalculation
    
    const updatedBadge = await page.locator('text=/\\d+\\.\\d+km/i').textContent();
    expect(updatedBadge).not.toBe(initialBadge);
  });

  test('mobile: distance badges sized correctly', async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 667 });
    
    await createPlace(page, {
      name: 'Place',
      lat: 1.3525,
      lng: 103.8200
    });
    
    const badge = page.locator('text=/\\d+\\.\\d+km/i').first();
    const box = await badge.boundingBox();
    
    expect(box?.height).toBeGreaterThanOrEqual(24);
  });

  test('shows travel time estimate', async ({ page }) => {
    await createPlace(page, {
      name: 'Walkable Place',
      lat: 1.3530,
      lng: 103.8205
    });
    
    await expect(page.locator('text=/min (walk|drive)/i')).toBeVisible();
  });
});
```

## Out of Scope

1. **Custom Distance Thresholds** - Fixed 2km/5km boundaries only
2. **Driving Routes** - Straight-line distance only, not road distance
3. **Traffic Considerations** - No real-time traffic data
4. **Multi-Stop Routes** - No route planning between multiple places
5. **Distance History** - No tracking of past distances
6. **Elevation** - Flat earth calculation, no altitude consideration
7. **Polygon Filters** - No drawing custom geographic boundaries
8. **Distance Sorting** - Places not auto-sorted by distance (use filter instead)

## Success Metrics

### Usage Metrics
- [ ] 60%+ of users grant location permission
- [ ] 50%+ of random picks use distance filter
- [ ] 80%+ of places have coordinates after 1 month
- [ ] Distance filter used in 40% of sessions

### Accuracy Metrics
- [ ] GPS accuracy < 100m on mobile 90% of time
- [ ] Haversine calculations accurate to 10m for < 10km distances
- [ ] Distance categories correctly assigned 100% of time
- [ ] No miscalculations reported by users

### Performance Metrics
- [ ] Location acquisition < 5 seconds average
- [ ] Distance calculation < 50ms for 100 places
- [ ] Batch calculations don't freeze UI
- [ ] Smooth updates when location changes

### User Experience Metrics
- [ ] Location permission acceptance rate > 60%
- [ ] < 5% of users report location errors
- [ ] Distance badges readable and clear
- [ ] 90%+ understand distance categories

---

**Version:** 1.0
**Last Updated:** February 9, 2026
**Dependencies:** Places (PRP-01), Browser Geolocation API
**Related PRPs:** PRP-05 (Random Picker), PRP-06 (Filtering), PRP-09 (Google Maps), PRP-12 (Mobile Optimization)
