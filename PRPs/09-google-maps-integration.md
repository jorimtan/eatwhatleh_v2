# PRP-09: Google Maps Integration

## Feature Overview

Google Maps Integration is an **advanced discovery feature** that enables users to find nearby eating places using the Google Places API and quickly add them to their collection. The feature provides one-click place discovery with automatic coordinate population, address extraction, and basic info import. This significantly accelerates the process of building a comprehensive place list while maintaining privacy through per-search location transmission.

**Key Capabilities:**
- Google Places API Nearby Search integration
- Configurable search radius (1km/2km/5km)
- Auto-populate place data (name, address, coordinates, price)
- Search filters (cuisine type, rating, open now status)
- Privacy-conscious design (location sent per search only)
- Photo previews (not stored)
- Google Place ID storage for future updates
- Manual category and dish assignment after import

## User Stories

### Primary Users
1. **New User** - Someone starting their place collection from scratch
2. **Location Scout** - User exploring a new neighborhood
3. **Quick Add Enthusiast** - Person wanting to rapidly build their list
4. **Mobile Discoverer** - Someone on-the-go finding nearby options

### User Stories

**As a new user**, I want to:
- Quickly populate my list with nearby places
- Avoid manually typing addresses and coordinates
- Discover places I didn't know about
- Start using the random picker immediately
- Import accurate location data

**As a location scout**, I want to:
- Explore places in a specific area
- Search by cuisine type in new neighborhoods
- See ratings and photos before adding
- Find hidden gems within walking distance
- Build area-specific collections

**As a quick add enthusiast**, I want to:
- Add multiple places in rapid succession
- Skip manual data entry for basic info
- Focus on customization (categories, dishes)
- Trust auto-populated data is accurate
- Batch add from search results

**As a mobile discoverer**, I want to:
- Use my current GPS location for search
- Find places while I'm out walking
- See results on a map (future)
- Add places I'm currently near
- Make snap decisions about where to eat

## User Flow

### First-Time Google Maps Search

```
1. User opens EatWhatLeh (new account, 0 places)
2. Clicks "🗺️ Search Nearby" button
3. First-time prompt: "Enable location to search nearby?"
4. User clicks "Allow"
5. Browser asks: "EatWhatLeh wants to know your location"
6. User grants permission
7. Search panel slides up from bottom (mobile) or opens modal (desktop)
8. Default settings:
   - Radius: 2km (selected)
   - Type: Restaurant (default)
   - Filters: None
9. User clicks "🔍 Search"
10. Loading animation shows
11. Results appear (10-20 places):
    - Place name
    - Address
    - ⭐ 4.5 rating
    - 💰💰 (Medium price)
    - 0.8km away
    - Photo thumbnail
12. User browses results
```

### Adding a Place from Google Maps

```
1. User sees "Som Tam Thai Restaurant" in results
2. Card shows:
   - Name: Som Tam Thai Restaurant
   - Address: 123 Orchard Rd, Singapore 238858
   - Rating: ⭐ 4.5 (123 reviews)
   - Price: 💰 (Google's Level 1 → Low)
   - Distance: 1.2km
   - Photo: [Storefront image]
3. User clicks "➕ Add This Place"
4. Add place form opens, pre-populated:
   - Name: "Som Tam Thai Restaurant"
   - Address: "123 Orchard Rd, Singapore 238858"
   - Lat: 1.3048
   - Lng: 103.8318
   - Price Level: Low (from Google)
   - Notes: [Empty - user can add]
5. Categories section (NOT from Google):
   - User manually checks: Thai, Halal
6. User clicks "Save Place"
7. Place created in database
8. Google Place ID stored: ChIJ...xyz
9. Success message: "Place added! Add dishes next?"
10. Option to:
    - Add dishes immediately
    - Continue searching
    - Close and see in main list
```

### Searching with Filters

```
User wants: "Vegan sushi within 1km, must be open now"

1. Opens search panel
2. Changes radius: 1km
3. Types keyword: "sushi"
4. Checks: "Open now only"
5. Minimum rating: 4.0
6. Clicks "Search"
7. API call to Google:
   GET https://maps.googleapis.com/maps/api/place/nearbysearch/json
   ?location=1.3521,103.8198
   &radius=1000
   &keyword=sushi
   &opennow=true
   &minprice=0
   &maxprice=4
   &key=API_KEY
8. Results filtered server-side by Google
9. Displays 3 matching places
10. User adds desired places
```

### Search in Different Location (Desktop)

```
User at home, wants to search near office

1. Opens search panel
2. Sees current location: "Using GPS: 1.3521, 103.8198"
3. Clicks "Change Location" (future enhancement)
4. Map appears, user pins office location
5. Or: Enters address manually
6. Search uses that location instead
7. Results show places near office
8. Adds to list for future office lunches
```

### Handling No Results

```
1. User searches: radius 1km, keyword "Mexican"
2. Google returns 0 results
3. UI shows:
   - "No places found matching your search"
   - Suggestions:
     - "Try increasing search radius"
     - "Remove keyword filter"
     - "Check if location is correct"
4. User increases radius to 5km
5. Re-searches
6. 2 results appear
```

### Price Level Mapping

```
Google returns price_level values:
- 0 (Free)
- 1 (Inexpensive)
- 2 (Moderate)
- 3 (Expensive)
- 4 (Very Expensive)
- undefined (No data)

Mapping to EatWhatLeh:
- Google 0-1 → Low
- Google 2-3 → Medium
- Google 4 → High
- undefined → default to Medium (user adjusts)

User sees in form:
"Price from Google: Level 2 (Moderate) → Medium"
Can edit dropdown to change if disagree
```

## Technical Requirements

### Google Places API Integration

```typescript
// lib/google-maps.ts
export interface GooglePlacesConfig {
  apiKey: string;
  baseUrl: string;
}

export interface GooglePlaceSearchParams {
  location: { lat: number; lng: number };
  radius: number;  // meters: 1000, 2000, 5000
  keyword?: string;
  type?: string;  // 'restaurant', 'cafe', 'bar'
  minRating?: number;  // 1-5
  openNow?: boolean;
}

export interface GooglePlaceResult {
  place_id: string;
  name: string;
  vicinity: string;  // Address
  geometry: {
    location: { lat: number; lng: number };
  };
  rating?: number;
  price_level?: number;  // 0-4
  photos?: Array<{
    photo_reference: string;
    width: number;
    height: number;
  }>;
  opening_hours?: {
    open_now: boolean;
  };
  types: string[];
}

/**
 * Search nearby places using Google Places API
 */
export async function searchNearbyPlaces(
  params: GooglePlaceSearchParams
): Promise<GooglePlaceResult[]> {
  const apiKey = process.env.GOOGLE_MAPS_API_KEY;
  
  if (!apiKey) {
    throw new Error('Google Maps API key not configured');
  }

  const url = new URL('https://maps.googleapis.com/maps/api/place/nearbysearch/json');
  
  url.searchParams.set('location', `${params.location.lat},${params.location.lng}`);
  url.searchParams.set('radius', params.radius.toString());
  url.searchParams.set('key', apiKey);
  
  if (params.keyword) url.searchParams.set('keyword', params.keyword);
  if (params.type) url.searchParams.set('type', params.type);
  if (params.openNow) url.searchParams.set('opennow', 'true');
  
  const response = await fetch(url.toString());
  
  if (!response.ok) {
    throw new Error(`Google API error: ${response.status}`);
  }
  
  const data = await response.json();
  
  if (data.status !== 'OK' && data.status !== 'ZERO_RESULTS') {
    throw new Error(`Google API status: ${data.status}`);
  }
  
  let results = data.results as GooglePlaceResult[];
  
  // Client-side filtering for rating (Google doesn't support minrating param)
  if (params.minRating) {
    results = results.filter(place => 
      place.rating !== undefined && place.rating >= params.minRating!
    );
  }
  
  return results;
}

/**
 * Get photo URL from photo reference
 */
export function getPhotoUrl(
  photoReference: string,
  maxWidth: number = 400
): string {
  const apiKey = process.env.GOOGLE_MAPS_API_KEY;
  return `https://maps.googleapis.com/maps/api/place/photo?maxwidth=${maxWidth}&photo_reference=${photoReference}&key=${apiKey}`;
}

/**
 * Map Google price level (0-4) to EatWhatLeh price level
 */
export function mapGooglePriceLevel(googlePrice?: number): 'low' | 'medium' | 'high' {
  if (googlePrice === undefined) return 'medium';  // Default
  if (googlePrice <= 1) return 'low';
  if (googlePrice <= 3) return 'medium';
  return 'high';
}
```

### TypeScript Types

```typescript
// lib/db.ts
export interface GooglePlaceImport {
  google_place_id: string;
  name: string;
  address: string;
  lat: number;
  lng: number;
  price_level: 'low' | 'medium' | 'high';
  google_rating?: number;
  photo_url?: string;  // Not stored, display only
}

// Existing Place interface includes:
export interface Place {
  // ... other fields
  google_place_id: string | null;  // Store for future updates
  // ...
}
```

### API Endpoints

#### POST /api/places/search-nearby
**Purpose:** Search Google Places API and return formatted results

**Request Body:**
```typescript
{
  user_lat: number;
  user_lng: number;
  radius: number;        // 1000, 2000, or 5000 meters
  keyword?: string;      // e.g., "thai", "sushi"
  type?: string;         // 'restaurant', 'cafe', 'bar'
  min_rating?: number;   // 1-5
  open_now?: boolean;
}
```

**Response:**
```typescript
{
  results: Array<{
    google_place_id: string;
    name: string;
    address: string;
    lat: number;
    lng: number;
    price_level: 'low' | 'medium' | 'high';
    google_price_original: number;  // 0-4 from Google
    rating: number;
    photo_url?: string;
    distance_km: number;  // Calculated from user location
    open_now?: boolean;
  }>;
  count: number;
  search_location: { lat: number; lng: number };
}
```

**Implementation:**
```typescript
// app/api/places/search-nearby/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { getSession } from '@/lib/auth';
import { searchNearbyPlaces, mapGooglePriceLevel, getPhotoUrl } from '@/lib/google-maps';
import { calculateHaversineDistance } from '@/lib/distance';

export async function POST(request: NextRequest) {
  const session = await getSession();
  if (!session) {
    return NextResponse.json({ error: 'Not authenticated' }, { status: 401 });
  }

  const body = await request.json();
  
  // Validate required fields
  if (!body.user_lat || !body.user_lng || !body.radius) {
    return NextResponse.json(
      { error: 'user_lat, user_lng, and radius are required' },
      { status: 400 }
    );
  }

  try {
    const googleResults = await searchNearbyPlaces({
      location: { lat: body.user_lat, lng: body.user_lng },
      radius: body.radius,
      keyword: body.keyword,
      type: body.type || 'restaurant',
      minRating: body.min_rating,
      openNow: body.open_now
    });

    const formattedResults = googleResults.map(place => ({
      google_place_id: place.place_id,
      name: place.name,
      address: place.vicinity,
      lat: place.geometry.location.lat,
      lng: place.geometry.location.lng,
      price_level: mapGooglePriceLevel(place.price_level),
      google_price_original: place.price_level,
      rating: place.rating || 0,
      photo_url: place.photos?.[0] 
        ? getPhotoUrl(place.photos[0].photo_reference, 400)
        : undefined,
      distance_km: calculateHaversineDistance(
        body.user_lat,
        body.user_lng,
        place.geometry.location.lat,
        place.geometry.location.lng
      ),
      open_now: place.opening_hours?.open_now
    }));

    // Sort by distance (closest first)
    formattedResults.sort((a, b) => a.distance_km - b.distance_km);

    return NextResponse.json({
      results: formattedResults,
      count: formattedResults.length,
      search_location: { lat: body.user_lat, lng: body.user_lng }
    });
  } catch (error: any) {
    console.error('Google Maps API error:', error);
    return NextResponse.json(
      { error: error.message || 'Failed to search places' },
      { status: 500 }
    );
  }
}
```

### Database Schema

```sql
-- No schema changes required
-- Existing google_place_id column in places table:

CREATE TABLE IF NOT EXISTS places (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id INTEGER NOT NULL,
  name TEXT NOT NULL,
  address TEXT,
  lat REAL,
  lng REAL,
  price_level TEXT NOT NULL CHECK(price_level IN ('low', 'medium', 'high')),
  notes TEXT,
  google_place_id TEXT,  -- Store for potential future updates
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_places_google_id ON places(google_place_id);
```

### Environment Configuration

```bash
# .env.local
GOOGLE_MAPS_API_KEY=AIzaSyC...xyz

# Required API enablement in Google Cloud Console:
# - Places API (New) OR Places API
# - Maps JavaScript API (optional, for future map display)

# API restrictions (recommended):
# - HTTP referrer restrictions for web app
# - API key restrictions to Places API only
# - Quota monitoring enabled
```

## UI Components

### Search Nearby Button

```tsx
// components/SearchNearbyButton.tsx
interface SearchNearbyButtonProps {
  onClick: () => void;
}

export function SearchNearbyButton({ onClick }: SearchNearbyButtonProps) {
  return (
    <button
      onClick={onClick}
      className="flex items-center space-x-2 px-4 py-3 bg-blue-500 text-white rounded-lg hover:bg-blue-600 shadow-md active:scale-95 transition-transform"
    >
      <span className="text-xl">🗺️</span>
      <span className="font-semibold">Search Nearby</span>
    </button>
  );
}
```

### Search Panel

```tsx
// components/GoogleSearchPanel.tsx
import { useState } from 'react';
import { getCurrentLocation } from '@/lib/geolocation';

interface SearchPanelProps {
  isOpen: boolean;
  onClose: () => void;
  onSelectPlace: (place: GooglePlaceImport) => void;
}

export function GoogleSearchPanel({ isOpen, onClose, onSelectPlace }: SearchPanelProps) {
  const [radius, setRadius] = useState(2000);  // Default 2km
  const [keyword, setKeyword] = useState('');
  const [type, setType] = useState('restaurant');
  const [minRating, setMinRating] = useState<number | undefined>();
  const [openNow, setOpenNow] = useState(false);
  const [results, setResults] = useState<any[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const handleSearch = async () => {
    setLoading(true);
    setError(null);

    try {
      const location = await getCurrentLocation();
      
      const response = await fetch('/api/places/search-nearby', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          user_lat: location.latitude,
          user_lng: location.longitude,
          radius,
          keyword: keyword || undefined,
          type,
          min_rating: minRating,
          open_now: openNow
        })
      });

      if (!response.ok) {
        throw new Error('Search failed');
      }

      const data = await response.json();
      setResults(data.results);
    } catch (err: any) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  if (!isOpen) return null;

  return (
    <div className="fixed inset-0 bg-black/50 flex items-end md:items-center justify-center z-50">
      <div className="bg-white dark:bg-gray-800 w-full md:max-w-4xl md:rounded-lg max-h-[90vh] overflow-y-auto">
        {/* Header */}
        <div className="sticky top-0 bg-white dark:bg-gray-800 border-b p-4 flex justify-between items-center">
          <h2 className="text-xl font-bold">Search Nearby Places</h2>
          <button onClick={onClose} className="text-2xl">&times;</button>
        </div>

        {/* Search Filters */}
        <div className="p-4 space-y-4 border-b">
          {/* Radius */}
          <div>
            <label className="block text-sm font-medium mb-2">Search Radius</label>
            <div className="grid grid-cols-3 gap-2">
              {[
                { value: 1000, label: '1 km' },
                { value: 2000, label: '2 km' },
                { value: 5000, label: '5 km' }
              ].map(option => (
                <button
                  key={option.value}
                  onClick={() => setRadius(option.value)}
                  className={`p-3 rounded border ${
                    radius === option.value
                      ? 'bg-blue-500 text-white border-blue-500'
                      : 'border-gray-300 hover:border-blue-400'
                  }`}
                >
                  {option.label}
                </button>
              ))}
            </div>
          </div>

          {/* Keyword */}
          <div>
            <label className="block text-sm font-medium mb-2">Cuisine/Keyword (optional)</label>
            <input
              type="text"
              value={keyword}
              onChange={(e) => setKeyword(e.target.value)}
              placeholder="e.g., thai, sushi, pizza"
              className="w-full p-3 border rounded focus:ring-2 focus:ring-blue-500"
            />
          </div>

          {/* Type */}
          <div>
            <label className="block text-sm font-medium mb-2">Place Type</label>
            <select
              value={type}
              onChange={(e) => setType(e.target.value)}
              className="w-full p-3 border rounded"
            >
              <option value="restaurant">Restaurant</option>
              <option value="cafe">Cafe</option>
              <option value="bar">Bar</option>
              <option value="food">Food (All)</option>
            </select>
          </div>

          {/* Additional Filters */}
          <div className="flex items-center space-x-4">
            <label className="flex items-center space-x-2">
              <input
                type="checkbox"
                checked={openNow}
                onChange={(e) => setOpenNow(e.target.checked)}
                className="w-5 h-5"
              />
              <span>Open now only</span>
            </label>
          </div>

          {/* Search Button */}
          <button
            onClick={handleSearch}
            disabled={loading}
            className="w-full p-4 bg-blue-500 text-white rounded-lg font-semibold hover:bg-blue-600 disabled:opacity-50 disabled:cursor-not-allowed"
          >
            {loading ? '🔍 Searching...' : '🔍 Search'}
          </button>
        </div>

        {/* Error */}
        {error && (
          <div className="p-4 bg-red-50 dark:bg-red-900/20 text-red-800 dark:text-red-200">
            ⚠️ {error}
          </div>
        )}

        {/* Results */}
        <div className="p-4">
          {results.length === 0 && !loading && (
            <p className="text-center text-gray-500 py-8">
              No places found. Try adjusting your search.
            </p>
          )}

          <div className="space-y-3">
            {results.map(place => (
              <PlaceResultCard
                key={place.google_place_id}
                place={place}
                onAdd={() => onSelectPlace(place)}
              />
            ))}
          </div>
        </div>
      </div>
    </div>
  );
}
```

### Place Result Card

```tsx
// components/PlaceResultCard.tsx
import { PriceBadge } from './PriceBadge';

interface PlaceResultCardProps {
  place: any;
  onAdd: () => void;
}

export function PlaceResultCard({ place, onAdd }: PlaceResultCardProps) {
  return (
    <div className="border rounded-lg p-4 hover:shadow-md transition-shadow">
      <div className="flex space-x-3">
        {/* Photo */}
        {place.photo_url && (
          <img
            src={place.photo_url}
            alt={place.name}
            className="w-24 h-24 object-cover rounded"
          />
        )}

        {/* Info */}
        <div className="flex-1">
          <h3 className="font-bold text-lg">{place.name}</h3>
          <p className="text-sm text-gray-600 dark:text-gray-400 line-clamp-1">
            {place.address}
          </p>
          
          <div className="flex items-center space-x-2 mt-2">
            {place.rating > 0 && (
              <span className="text-sm">⭐ {place.rating.toFixed(1)}</span>
            )}
            <PriceBadge level={place.price_level} />
            <span className="text-sm text-gray-500">
              {place.distance_km.toFixed(1)}km away
            </span>
            {place.open_now !== undefined && (
              <span className={`text-xs px-2 py-1 rounded ${
                place.open_now ? 'bg-green-100 text-green-800' : 'bg-red-100 text-red-800'
              }`}>
                {place.open_now ? 'Open' : 'Closed'}
              </span>
            )}
          </div>
        </div>

        {/* Add Button */}
        <button
          onClick={onAdd}
          className="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600 self-start whitespace-nowrap"
        >
          ➕ Add
        </button>
      </div>
    </div>
  );
}
```

### Mobile Optimization

```css
/* Search panel slides up from bottom on mobile */
@media (max-width: 768px) {
  .search-panel {
    border-radius: 1rem 1rem 0 0;
    animation: slideUp 0.3s ease-out;
  }
}

@keyframes slideUp {
  from {
    transform: translateY(100%);
  }
  to {
    transform: translateY(0);
  }
}

/* Touch-friendly search buttons */
.search-panel button {
  min-height: 48px;
  touch-action: manipulation;
}

/* Image optimization */
.place-result-card img {
  object-fit: cover;
  background-color: #f0f0f0;
}
```

## Edge Cases

### 1. No Google Maps API Key
**Scenario:** Environment variable not set
**Handling:**
- Feature hidden/disabled in UI
- Button shows tooltip: "Google Maps not configured"
- Admin sees alert in console
- Fallback to manual place entry

### 2. API Quota Exceeded
**Scenario:** Too many searches, hit daily limit
**Handling:**
- API returns quota error
- User sees: "Search temporarily unavailable. Try again later."
- Suggest manual entry
- Admin receives quota alert email

### 3. Invalid API Key
**Scenario:** Wrong or expired key
**Handling:**
- API returns authentication error
- Log error server-side
- User sees generic error message
- Admin notification for immediate fix

### 4. Location Permission Denied
**Scenario:** User blocks geolocation
**Handling:**
- Search button shows tooltip: "Enable location first"
- Link to instructions
- Alternative: manual address entry (future)
- Fall back to IP geolocation (less accurate)

### 5. No Results for Search
**Scenario:** Obscure keywords or remote location
**Handling:**
- "No places found" message
- Suggestions:
  - Increase radius
  - Remove keyword
  - Try different search term
- Option to search again with adjusted params

### 6. Duplicate Place Detection
**Scenario:** Place already in user's list
**Handling:**
- Check google_place_id before adding
- Show warning: "Place already in your list"
- Option to view existing place
- Prevent duplicate creation

### 7. Null/Missing Google Data
**Scenario:** Place has no price, rating, or photo
**Handling:**
- Default price to Medium if undefined
- Rating shows "--" if missing
- Placeholder image if no photo
- Address required, skip if missing

### 8. Very Slow API Response
**Scenario:** Google API takes > 10 seconds
**Handling:**
- Add timeout to fetch (10s)
- Show loading spinner
- Timeout error: "Search taking too long, try again"
- Cancel button to abort request

### 9. Invalid Coordinates from Google
**Scenario:** Lat/lng out of valid range
**Handling:**
- Validate: lat -90 to 90, lng -180 to 180
- Skip invalid results
- Log warning
- Continue with valid results

### 10. Place ID Changes (Rare)
**Scenario:** Google updates Place ID for location
**Handling:**
- Store original ID
- Future feature: refresh place data by ID
- Manual update required if ID changes
- Not critical for MVP

## Acceptance Criteria

### Functional Requirements
- [ ] Search returns places within specified radius
- [ ] Keyword filter works correctly
- [ ] Open now filter excludes closed places
- [ ] Min rating filter applies correctly
- [ ] Results sorted by distance
- [ ] Price level mapped correctly from Google scale
- [ ] Photos display properly (not cached/stored)
- [ ] Add button imports place data accurately

### UI/UX Requirements
- [ ] Search panel accessible via button
- [ ] Radius selection clear (1km/2km/5km)
- [ ] Loading state shown during search
- [ ] Results display with photo, rating, distance
- [ ] Mobile: panel slides from bottom
- [ ] Desktop: modal in center
- [ ] Close button works
- [ ] Error messages user-friendly

### Data Integrity Requirements
- [ ] Google Place ID stored correctly
- [ ] Coordinates accurate to 6 decimals
- [ ] Address imported as-is
- [ ] Price level validated before save
- [ ] Duplicate detection works
- [ ] No data stored beyond Place ID

### Performance Requirements
- [ ] Search completes in < 5 seconds
- [ ] Photos lazy-loaded
- [ ] API calls throttled (1 per 2 seconds)
- [ ] Results render smoothly (no jank)

### Privacy Requirements
- [ ] User location ONLY sent during active search
- [ ] Location not stored server-side
- [ ] Google privacy policy linked
- [ ] User understands data sent to Google
- [ ] API key secure (env variable, not exposed client-side)

### Error Handling Requirements
- [ ] Invalid API key detected and logged
- [ ] Quota exceeded message shown
- [ ] Network errors handled gracefully
- [ ] Timeout after 10 seconds
- [ ] Validation errors displayed clearly

## Testing Requirements

### Unit Tests

```typescript
// lib/google-maps.test.ts
describe('mapGooglePriceLevel', () => {
  test('maps 0-1 to low', () => {
    expect(mapGooglePriceLevel(0)).toBe('low');
    expect(mapGooglePriceLevel(1)).toBe('low');
  });

  test('maps 2-3 to medium', () => {
    expect(mapGooglePriceLevel(2)).toBe('medium');
    expect(mapGooglePriceLevel(3)).toBe('medium');
  });

  test('maps 4 to high', () => {
    expect(mapGooglePriceLevel(4)).toBe('high');
  });

  test('defaults undefined to medium', () => {
    expect(mapGooglePriceLevel(undefined)).toBe('medium');
  });
});

describe('searchNearbyPlaces', () => {
  test('constructs correct API URL', async () => {
    // Mock fetch
    const mockFetch = vi.fn().mockResolvedValue({
      ok: true,
      json: async () => ({ status: 'OK', results: [] })
    });
    global.fetch = mockFetch;

    await searchNearbyPlaces({
      location: { lat: 1.3521, lng: 103.8198 },
      radius: 2000,
      keyword: 'thai'
    });

    expect(mockFetch).toHaveBeenCalledWith(
      expect.stringContaining('location=1.3521,103.8198')
    );
    expect(mockFetch).toHaveBeenCalledWith(
      expect.stringContaining('radius=2000')
    );
    expect(mockFetch).toHaveBeenCalledWith(
      expect.stringContaining('keyword=thai')
    );
  });
});
```

### E2E Tests (Playwright)

```typescript
// tests/09-google-maps-integration.spec.ts
import { test, expect } from '@playwright/test';
import { authenticate } from './helpers';

test.describe('Google Maps Integration', () => {
  test.beforeEach(async ({ page, context }) => {
    await authenticate(page);
    await context.grantPermissions(['geolocation']);
    await context.setGeolocation({ latitude: 1.3521, longitude: 103.8198 });
  });

  test('opens search panel', async ({ page }) => {
    await page.click('button:has-text("Search Nearby")');
    await expect(page.locator('text=Search Nearby Places')).toBeVisible();
  });

  test('performs search with default params', async ({ page }) => {
    await page.click('button:has-text("Search Nearby")');
    await page.click('button:has-text("Search")');
    
    await expect(page.locator('.place-result-card').first()).toBeVisible({ timeout: 10000 });
  });

  test('filters by keyword', async ({ page }) => {
    await page.click('button:has-text("Search Nearby")');
    await page.fill('input[placeholder*="thai"]', 'thai');
    await page.click('button:has-text("Search")');
    
    // Wait for results
    await page.waitForSelector('.place-result-card', { timeout: 10000 });
    
    // Verify results contain keyword (approximate)
    const firstResult = await page.locator('.place-result-card').first().textContent();
    expect(firstResult?.toLowerCase()).toContain('thai');
  });

  test('adds place from search results', async ({ page }) => {
    await page.click('button:has-text("Search Nearby")');
    await page.click('button:has-text("Search")');
    await page.waitForSelector('.place-result-card', { timeout: 10000 });
    
    const placeName = await page.locator('.place-result-card h3').first().textContent();
    
    await page.click('.place-result-card button:has-text("Add")').first();
    
    // Form should be pre-populated
    await expect(page.locator(`input[value="${placeName}"]`)).toBeVisible();
  });

  test('changes search radius', async ({ page }) => {
    await page.click('button:has-text("Search Nearby")');
    
    await page.click('button:has-text("5 km")');
    await expect(page.locator('button:has-text("5 km")').first()).toHaveClass(/bg-blue-500/);
  });

  test('mobile: search panel slides from bottom', async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 667 });
    
    await page.click('button:has-text("Search Nearby")');
    
    const panel = page.locator('.search-panel');
    await expect(panel).toBeVisible();
    
    // Check it's at bottom (implementation-dependent)
  });

  test('handles no results gracefully', async ({ page }) => {
    await page.click('button:has-text("Search Nearby")');
    await page.fill('input[placeholder*="thai"]', 'xyznonexistent');
    await page.click('button:has-text("Search")');
    
    await expect(page.locator('text=No places found')).toBeVisible({ timeout: 10000 });
  });
});
```

## Out of Scope

1. **Place Details Page** - No full Google place details view
2. **Map Display** - No embedded Google Maps (future)
3. **Directions** - No routing/navigation features
4. **Reviews Import** - Google reviews not imported
5. **Photos Storage** - Photos displayed but not saved
6. **Auto-Update** - No automatic refresh of place data
7. **Batch Import** - No multi-select add (one at a time)
8. **TextSearch API** - Only Nearby Search, not Text Search

## Success Metrics

### Usage Metrics
- [ ] 40%+ of users try Google search feature
- [ ] Average 5-10 places added via Google per user
- [ ] 70%+ of searched places get added
- [ ] Feature used within first 3 sessions

### Data Quality Metrics
- [ ] 90%+ imported addresses correct
- [ ] 95%+ coordinate accuracy verified
- [ ] < 5% duplicates created
- [ ] 80%+ price mappings acceptable to users

### Performance Metrics
- [ ] Average search < 3 seconds
- [ ] API errors < 2% of searches
- [ ] Photo loads < 1 second
- [ ] No UI freezing during search

### User Experience Metrics
- [ ] 80%+ understand how to use feature
- [ ] < 10% abandonment rate during search
- [ ] 85%+ satisfaction with imported data quality
- [ ] < 5% error rate

---

**Version:** 1.0
**Last Updated:** February 9, 2026
**Dependencies:** Places (PRP-01), Distance Calculation (PRP-07), Google Places API, Browser Geolocation API
**Related PRPs:** PRP-07 (Distance), PRP-08 (Price Levels), PRP-12 (Mobile Optimization)
