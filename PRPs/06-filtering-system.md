# PRP-06: Multi-Criteria Filtering System

## Feature Overview

The Filtering System allows users to narrow down their place selection using multiple criteria before making a random pick. It supports four independent filter types (categories, tags, distance, price) that combine with AND logic while using OR logic within each filter type. Real-time filter counters show how many places match the current selection, providing immediate feedback and preventing empty results.

**Key Capabilities:**
- Category filtering by cuisine type (Thai, Italian, Japanese, Korean, etc.)
- Tag filtering at dish level for dietary requirements (Halal, Vegan, Vegetarian)
- Distance filtering based on GPS proximity (Near/Medium/Far)
- Price filtering by budget level (Low/Medium/High)
- Real-time counter showing matching places
- Combined filters use AND logic across types
- OR logic within each filter type
- Mobile-optimized checkbox/toggle interface

## User Stories

### Primary Users
1. **Group Decision Maker** - Someone filtering options to meet group constraints
2. **Diet-Conscious Diner** - Person with dietary restrictions
3. **Budget-Aware Explorer** - User filtering by price and distance
4. **Cuisine Seeker** - Someone looking for specific food types

### User Stories

**As a group decision maker**, I want to:
- Apply multiple filters that everyone agrees on
- See how many places match before clicking "Pick for Me!"
- Quickly enable/disable filters to find more options
- Trust that all selected criteria are met in results

**As a diet-conscious diner**, I want to:
- Filter by dietary tags (Halal, Vegan) at dish level
- Combine dietary needs with cuisine preferences
- Ensure returned places have suitable dishes
- See tag badges on matching dishes

**As a budget-aware explorer**, I want to:
- Filter by price level to stay within budget
- Combine price with distance to find affordable nearby options
- Check multiple price levels if flexible
- Avoid expensive surprises

**As a cuisine seeker**, I want to:
- Select multiple cuisines (Thai OR Japanese)
- Combine with other filters (Near + Low price)
- Quickly toggle cuisines on/off
- Discover places that match my taste

## User Flow

### Basic Filtering (Single Filter Type)

```
1. User opens main page with all places visible
2. User sees filter sections:
   - Categories (cuisine type)
   - Tags (dietary needs)
   - Distance (proximity)
   - Price (budget)
3. Counter shows: "25 places match your filters"
4. User checks "Thai" in Categories
5. Counter updates immediately: "8 places match your filters"
6. Place list re-renders showing only Thai places
7. User clicks "Pick for Me!"
8. Random pick from 8 Thai places
```

### Combined Filtering (Typical Group Scenario)

```
Group discussion:
- "We want Thai or Japanese"
- "Must be Halal"
- "Somewhere nearby"
- "Budget-friendly"

User applies filters:
1. Checks: Thai (category)
2. Counter: "15 places"
3. Checks: Japanese (category)
4. Counter: "22 places" (Thai OR Japanese)
5. Checks: Halal (tag)
6. Counter: "9 places" (Thai/Japanese AND Halal dishes)
7. Checks: Near (distance)
8. Counter: "5 places" (previous AND within 2km)
9. Checks: Low (price)
10. Counter: "3 places" (previous AND low price)
11. Message: "3 places match your filters"
12. User clicks "Pick for Me!"
13. Random selection from 3 matching places
```

### No Matches Scenario

```
1. User applies restrictive filters:
   - Italian + Japanese (cuisines that don't overlap)
   - Far (only distant places)
   - High (expensive)
2. Counter shows: "0 places match your filters"
3. "Pick for Me!" button becomes disabled
4. Warning message: "No places match your filters. Try:"
   - "Removing some filters"
   - "Adding more places to your list"
5. User unchecks Japanese
6. Counter updates: "2 places match"
7. Button re-enables
```

### Filter Adjustment Flow

```
1. User starts with no filters (all places visible)
2. Applies filters incrementally
3. Watches counter after each change
4. If counter reaches 0:
   - Remove last filter added
   - Or adjust to less restrictive options
5. If counter too high (e.g., 50 places):
   - Add more filters to narrow down
6. Find sweet spot: 3-10 matching places
7. Click "Pick for Me!"
```

## Technical Requirements

### Filter Logic Implementation

```typescript
// Filtering logic in lib/db.ts or API route
function filterPlaces(
  allPlaces: PlaceWithCategoriesAndDishes[],
  filters: FilterCriteria,
  userLocation?: { lat: number; lng: number }
): PlaceWithCategoriesAndDishes[] {
  let filtered = allPlaces;

  // 1. Category Filter (OR logic within)
  if (filters.categories && filters.categories.length > 0) {
    filtered = filtered.filter(place => 
      place.categories.some(cat => 
        filters.categories!.includes(cat.id.toString())
      )
    );
  }

  // 2. Tag Filter (OR logic within, dish-level)
  if (filters.tags && filters.tags.length > 0) {
    filtered = filtered.filter(place =>
      place.dishes.some(dish =>
        dish.tags.some(tag =>
          filters.tags!.includes(tag.id.toString())
        )
      )
    );
  }

  // 3. Distance Filter (requires user location and place coordinates)
  if (filters.distance && filters.distance.length > 0 && userLocation) {
    filtered = filtered.filter(place => {
      if (!place.lat || !place.lng) return false;
      
      const distanceKm = calculateHaversineDistance(
        userLocation.lat,
        userLocation.lng,
        place.lat,
        place.lng
      );

      return filters.distance!.some(category => {
        if (category === 'near') return distanceKm < 2;
        if (category === 'medium') return distanceKm >= 2 && distanceKm <= 5;
        if (category === 'far') return distanceKm > 5;
        return false;
      });
    });
  }

  // 4. Price Filter (OR logic within)
  if (filters.price && filters.price.length > 0) {
    filtered = filtered.filter(place =>
      filters.price!.includes(place.price_level)
    );
  }

  return filtered;
}

interface FilterCriteria {
  categories?: string[];  // Category IDs
  tags?: string[];        // Tag IDs
  distance?: ('near' | 'medium' | 'far')[];
  price?: ('low' | 'medium' | 'high')[];
}
```

### TypeScript Types

```typescript
// lib/db.ts
export interface FilterState {
  categories: string[];
  tags: string[];
  distance: ('near' | 'medium' | 'far')[];
  price: ('low' | 'medium' | 'high')[];
}

export interface FilterCount {
  total: number;
  message: string;  // "X places match your filters"
}

// Client-side filter component state
interface FilterComponentState {
  filters: FilterState;
  matchCount: number;
  isCalculating: boolean;
  userLocation: { lat: number; lng: number } | null;
}
```

### API Endpoints

#### GET /api/places
**Purpose:** List all places with optional filtering

**Query Parameters:**
```typescript
{
  categories?: string,    // Comma-separated category IDs
  tags?: string,          // Comma-separated tag IDs
  distance?: string,      // Comma-separated: 'near', 'medium', 'far'
  price?: string,         // Comma-separated: 'low', 'medium', 'high'
  user_lat?: number,      // Required if distance filter used
  user_lng?: number       // Required if distance filter used
}
```

**Response:**
```typescript
{
  places: PlaceWithCategoriesAndDishes[],
  count: number,
  filters_applied: FilterState
}
```

**Implementation Example:**
```typescript
// app/api/places/route.ts
export async function GET(request: NextRequest) {
  const session = await getSession();
  if (!session) return NextResponse.json({ error: 'Not authenticated' }, { status: 401 });

  const { searchParams } = new URL(request.url);
  
  const filters: FilterCriteria = {
    categories: searchParams.get('categories')?.split(',').filter(Boolean),
    tags: searchParams.get('tags')?.split(',').filter(Boolean),
    distance: searchParams.get('distance')?.split(',') as any,
    price: searchParams.get('price')?.split(',') as any,
  };

  const userLat = searchParams.get('user_lat');
  const userLng = searchParams.get('user_lng');
  const userLocation = userLat && userLng 
    ? { lat: parseFloat(userLat), lng: parseFloat(userLng) }
    : undefined;

  const allPlaces = placeDB.getPlacesWithCategoriesAndDishes(session.userId);
  const filtered = filterPlaces(allPlaces, filters, userLocation);

  return NextResponse.json({
    places: filtered,
    count: filtered.length,
    filters_applied: filters
  });
}
```

#### GET /api/places/count
**Purpose:** Get count of matching places without fetching full data (optimization)

**Query Parameters:** Same as GET /api/places

**Response:**
```typescript
{
  count: number,
  message: string  // "X places match your filters"
}
```

### Database Schema

No new tables required. Uses existing:
- `places` - filtered by price_level
- `places_categories` - for category filtering
- `dishes_tags` - for tag filtering
- Coordinates (lat/lng in places) - for distance filtering

### Client-Side Filter State Management

```typescript
// app/page.tsx (React component)
const [filters, setFilters] = useState<FilterState>({
  categories: [],
  tags: [],
  distance: [],
  price: []
});

const [matchCount, setMatchCount] = useState<number>(0);
const [userLocation, setUserLocation] = useState<{ lat: number; lng: number } | null>(null);

// Update count whenever filters change
useEffect(() => {
  const fetchCount = async () => {
    const params = new URLSearchParams();
    
    if (filters.categories.length) params.set('categories', filters.categories.join(','));
    if (filters.tags.length) params.set('tags', filters.tags.join(','));
    if (filters.distance.length && userLocation) {
      params.set('distance', filters.distance.join(','));
      params.set('user_lat', userLocation.lat.toString());
      params.set('user_lng', userLocation.lng.toString());
    }
    if (filters.price.length) params.set('price', filters.price.join(','));

    const response = await fetch(`/api/places/count?${params}`);
    const data = await response.json();
    setMatchCount(data.count);
  };

  fetchCount();
}, [filters, userLocation]);

// Toggle filter handlers
const toggleCategory = (categoryId: string) => {
  setFilters(prev => ({
    ...prev,
    categories: prev.categories.includes(categoryId)
      ? prev.categories.filter(id => id !== categoryId)
      : [...prev.categories, categoryId]
  }));
};

const toggleTag = (tagId: string) => {
  setFilters(prev => ({
    ...prev,
    tags: prev.tags.includes(tagId)
      ? prev.tags.filter(id => id !== tagId)
      : [...prev.tags, tagId]
  }));
};

const toggleDistance = (category: 'near' | 'medium' | 'far') => {
  setFilters(prev => ({
    ...prev,
    distance: prev.distance.includes(category)
      ? prev.distance.filter(d => d !== category)
      : [...prev.distance, category]
  }));
};

const togglePrice = (level: 'low' | 'medium' | 'high') => {
  setFilters(prev => ({
    ...prev,
    price: prev.price.includes(level)
      ? prev.price.filter(p => p !== level)
      : [...prev.price, level]
  }));
};
```

## UI Components

### Filter Panel Layout

```tsx
// Mobile-first filter panel
<div className="filters-panel bg-white dark:bg-gray-800 p-4 rounded-lg shadow mb-6">
  {/* Filter Counter */}
  <div className="filter-count text-center mb-4 p-3 bg-blue-50 dark:bg-blue-900/20 rounded">
    <p className="text-2xl font-bold text-blue-600 dark:text-blue-400">
      {matchCount}
    </p>
    <p className="text-sm text-gray-600 dark:text-gray-400">
      {matchCount === 1 ? 'place matches' : 'places match'} your filters
    </p>
  </div>

  {/* Category Filter */}
  <div className="filter-section mb-6">
    <h3 className="font-semibold mb-2 text-lg">Categories (Cuisine)</h3>
    <div className="grid grid-cols-2 gap-2">
      {categories.map(cat => (
        <label 
          key={cat.id} 
          className="flex items-center space-x-2 p-3 border rounded cursor-pointer hover:bg-gray-50 dark:hover:bg-gray-700 touch-manipulation"
        >
          <input
            type="checkbox"
            className="w-5 h-5 min-w-[20px] min-h-[20px]"
            checked={filters.categories.includes(cat.id.toString())}
            onChange={() => toggleCategory(cat.id.toString())}
          />
          <span className={`badge badge-${cat.color}`}>{cat.name}</span>
        </label>
      ))}
    </div>
  </div>

  {/* Tag Filter */}
  <div className="filter-section mb-6">
    <h3 className="font-semibold mb-2 text-lg">Dietary Tags (Dish-level)</h3>
    <p className="text-xs text-gray-500 mb-2">Shows places with dishes matching these tags</p>
    <div className="grid grid-cols-2 gap-2">
      {tags.map(tag => (
        <label 
          key={tag.id}
          className="flex items-center space-x-2 p-3 border rounded cursor-pointer hover:bg-gray-50 dark:hover:bg-gray-700 touch-manipulation"
        >
          <input
            type="checkbox"
            className="w-5 h-5 min-w-[20px] min-h-[20px]"
            checked={filters.tags.includes(tag.id.toString())}
            onChange={() => toggleTag(tag.id.toString())}
          />
          <span className={`badge badge-${tag.color}`}>{tag.name}</span>
        </label>
      ))}
    </div>
  </div>

  {/* Distance Filter */}
  <div className="filter-section mb-6">
    <h3 className="font-semibold mb-2 text-lg">Distance</h3>
    {!userLocation ? (
      <button 
        onClick={requestLocation}
        className="w-full p-3 bg-blue-500 text-white rounded hover:bg-blue-600"
      >
        📍 Enable Location for Distance Filter
      </button>
    ) : (
      <div className="space-y-2">
        {[
          { value: 'near', label: 'Near (<2km)', emoji: '🚶' },
          { value: 'medium', label: 'Medium (2-5km)', emoji: '🚗' },
          { value: 'far', label: 'Far (>5km)', emoji: '🚕' }
        ].map(option => (
          <label 
            key={option.value}
            className="flex items-center space-x-2 p-3 border rounded cursor-pointer hover:bg-gray-50 dark:hover:bg-gray-700 touch-manipulation"
          >
            <input
              type="checkbox"
              className="w-5 h-5 min-w-[20px] min-h-[20px]"
              checked={filters.distance.includes(option.value as any)}
              onChange={() => toggleDistance(option.value as any)}
            />
            <span>{option.emoji} {option.label}</span>
          </label>
        ))}
      </div>
    )}
  </div>

  {/* Price Filter */}
  <div className="filter-section mb-4">
    <h3 className="font-semibold mb-2 text-lg">Price Level</h3>
    <div className="space-y-2">
      {[
        { value: 'low', label: 'Low', emoji: '💰' },
        { value: 'medium', label: 'Medium', emoji: '💰💰' },
        { value: 'high', label: 'High', emoji: '💰💰💰' }
      ].map(option => (
        <label 
          key={option.value}
          className="flex items-center space-x-2 p-3 border rounded cursor-pointer hover:bg-gray-50 dark:hover:bg-gray-700 touch-manipulation"
        >
          <input
            type="checkbox"
            className="w-5 h-5 min-w-[20px] min-h-[20px]"
            checked={filters.price.includes(option.value as any)}
            onChange={() => togglePrice(option.value as any)}
          />
          <span>{option.emoji} {option.label}</span>
        </label>
      ))}
    </div>
  </div>

  {/* Clear All Button */}
  <button
    onClick={clearAllFilters}
    className="w-full p-3 border border-gray-300 rounded hover:bg-gray-50 dark:hover:bg-gray-700"
  >
    Clear All Filters
  </button>
</div>
```

### Filter Counter Component

```tsx
// Prominent display of match count
<div className="match-counter sticky top-0 z-10 bg-blue-500 text-white p-4 text-center shadow-md">
  <div className="text-3xl font-bold">{matchCount}</div>
  <div className="text-sm">
    {matchCount === 0 ? 'No places match' : 
     matchCount === 1 ? 'place matches your filters' :
     'places match your filters'}
  </div>
  {matchCount === 0 && (
    <div className="text-xs mt-2 opacity-90">
      Try removing filters or add more places
    </div>
  )}
</div>
```

### Mobile Optimization

```css
/* Touch-friendly checkboxes */
input[type="checkbox"] {
  min-width: 20px;
  min-height: 20px;
  cursor: pointer;
}

/* Adequate tap targets */
.filter-section label {
  min-height: 48px;  /* Android Material Design minimum */
  touch-action: manipulation;  /* Prevents zoom on double-tap */
}

/* Smooth transitions */
.filter-count {
  transition: all 0.2s ease-in-out;
}

/* Mobile-first grid */
.filters-panel {
  display: grid;
  gap: 1.5rem;
}

@media (min-width: 768px) {
  /* Tablet: 2-column layout */
  .filter-section {
    grid-column: span 1;
  }
}

@media (min-width: 1024px) {
  /* Desktop: 4-column layout */
  .filters-panel {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

## Edge Cases

### 1. No Location Permission
**Scenario:** User denies geolocation permission
**Handling:**
- Distance filter disabled with explanation
- Button prompts: "Enable Location for Distance Filter"
- Other filters still functional
- No error shown, just unavailable state

### 2. Places Without Coordinates
**Scenario:** Some places lack lat/lng
**Handling:**
- When distance filter active, exclude places without coordinates
- Counter reflects this exclusion
- Warning: "Distance filter excludes X places without coordinates"

### 3. No Dishes with Tags
**Scenario:** Place has no dishes or dishes have no tags
**Handling:**
- Tag filter excludes places with no matching dish tags
- Even if place has correct category/price/distance
- Counter accurately reflects dish-level filtering

### 4. All Filters Disabled
**Scenario:** User unchecks all filters
**Handling:**
- Show all places (no filtering)
- Counter shows total place count
- Random picker works on full dataset

### 5. Filter Combination Yields Zero Results
**Scenario:** Overly restrictive filters
**Handling:**
- Disable "Pick for Me!" button
- Show "0 places match" in large text
- Suggest: "Remove some filters"
- Highlight which filter types are active

### 6. Real-time Counter Performance
**Scenario:** User changes filters rapidly
**Handling:**
- Debounce API calls (300ms delay)
- Show loading spinner during calculation
- Use optimistic UI updates for instant feedback
- Cancel in-flight requests when filters change

### 7. Slow Distance Calculation
**Scenario:** 100+ places with coordinates
**Handling:**
- Calculate distance client-side for better performance
- Use Web Worker for heavy calculations (optional)
- Cache distance results per location change
- Update only when location or places change

### 8. Network Failure
**Scenario:** API call fails during filtering
**Handling:**
- Show last known count
- Display warning: "Unable to update count"
- Retry button
- Filters still toggle visually

## Acceptance Criteria

### Functional Requirements
- [ ] Category filter supports multiple selections (OR logic)
- [ ] Tag filter checks dishes, not just places
- [ ] Distance filter requires user location
- [ ] Price filter works independently of other filters
- [ ] All filters combine with AND logic
- [ ] Filter counter updates in real-time
- [ ] Zero matches disables "Pick for Me!" button
- [ ] Clear All button resets all filters instantly

### UI/UX Requirements
- [ ] Filter panel visible on page load
- [ ] Checkboxes are touch-friendly (20px+ size)
- [ ] Filter labels clearly describe each option
- [ ] Match counter prominently displayed
- [ ] Warning shown when 0 matches
- [ ] Smooth transitions when count changes
- [ ] Mobile: filters stack vertically
- [ ] Desktop: filters in grid layout

### Performance Requirements
- [ ] Filter count updates in < 500ms
- [ ] Debounced API calls prevent spam
- [ ] Client-side filtering for < 50 places
- [ ] Server-side filtering for 50+ places
- [ ] No UI freezing during calculation
- [ ] Smooth scrolling with filters applied

### Accessibility Requirements
- [ ] Keyboard navigation works for all checkboxes
- [ ] Screen reader announces match count
- [ ] Focus visible on keyboard navigation
- [ ] Color contrast meets WCAG AA standards
- [ ] Filter labels associated with inputs
- [ ] Error messages read by screen readers

### Data Integrity Requirements
- [ ] Filtering never mutates place data
- [ ] Count always matches actual filtered results
- [ ] Distance calculations accurate to 2 decimal places
- [ ] Tag filter correctly checks all dishes
- [ ] Category filter checks junction table

## Testing Requirements

### Unit Tests (Vitest/Jest)

```typescript
describe('filterPlaces function', () => {
  test('filters by single category', () => {
    const places = [
      { id: 1, categories: [{ id: 1, name: 'Thai' }] },
      { id: 2, categories: [{ id: 2, name: 'Italian' }] }
    ];
    const filtered = filterPlaces(places, { categories: ['1'] });
    expect(filtered).toHaveLength(1);
    expect(filtered[0].id).toBe(1);
  });

  test('filters by multiple categories with OR logic', () => {
    const places = [
      { id: 1, categories: [{ id: 1, name: 'Thai' }] },
      { id: 2, categories: [{ id: 2, name: 'Italian' }] },
      { id: 3, categories: [{ id: 3, name: 'Korean' }] }
    ];
    const filtered = filterPlaces(places, { categories: ['1', '2'] });
    expect(filtered).toHaveLength(2);
  });

  test('filters by dish tags', () => {
    const places = [
      { 
        id: 1, 
        dishes: [{ tags: [{ id: 1, name: 'Halal' }] }]
      },
      { 
        id: 2, 
        dishes: [{ tags: [{ id: 2, name: 'Vegan' }] }]
      }
    ];
    const filtered = filterPlaces(places, { tags: ['1'] });
    expect(filtered).toHaveLength(1);
    expect(filtered[0].id).toBe(1);
  });

  test('combines filters with AND logic', () => {
    const places = [
      {
        id: 1,
        categories: [{ id: 1, name: 'Thai' }],
        price_level: 'low',
        dishes: [{ tags: [{ id: 1, name: 'Halal' }] }]
      },
      {
        id: 2,
        categories: [{ id: 1, name: 'Thai' }],
        price_level: 'high',
        dishes: [{ tags: [{ id: 1, name: 'Halal' }] }]
      }
    ];
    const filtered = filterPlaces(places, {
      categories: ['1'],
      tags: ['1'],
      price: ['low']
    });
    expect(filtered).toHaveLength(1);
    expect(filtered[0].id).toBe(1);
  });

  test('returns empty array when no matches', () => {
    const places = [{ id: 1, categories: [{ id: 1, name: 'Thai' }] }];
    const filtered = filterPlaces(places, { categories: ['999'] });
    expect(filtered).toHaveLength(0);
  });

  test('returns all places when no filters', () => {
    const places = [
      { id: 1, categories: [] },
      { id: 2, categories: [] }
    ];
    const filtered = filterPlaces(places, {});
    expect(filtered).toHaveLength(2);
  });
});
```

### E2E Tests (Playwright)

```typescript
// tests/06-filtering-system.spec.ts
import { test, expect } from '@playwright/test';
import { authenticate, createPlace, createTag } from './helpers';

test.describe('Filtering System', () => {
  test.beforeEach(async ({ page }) => {
    await authenticate(page);
  });

  test('updates counter when category filter changes', async ({ page }) => {
    await createPlace(page, { name: 'Thai Place', categories: ['Thai'] });
    await createPlace(page, { name: 'Italian Place', categories: ['Italian'] });
    
    await expect(page.locator('text=/2 places/i')).toBeVisible();
    
    await page.check('input[value="thai"]');
    await expect(page.locator('text=/1 place matches/i')).toBeVisible();
    
    await page.check('input[value="italian"]');
    await expect(page.locator('text=/2 places match/i')).toBeVisible();
  });

  test('tag filter works at dish level', async ({ page }) => {
    await createPlace(page, { 
      name: 'Place with Halal',
      dishes: [{ name: 'Dish', tags: ['Halal'] }]
    });
    await createPlace(page, { 
      name: 'Place without Halal',
      dishes: [{ name: 'Dish', tags: ['Vegan'] }]
    });
    
    await page.check('input[value="halal"]');
    await expect(page.locator('text=/1 place matches/i')).toBeVisible();
    await expect(page.locator('text=Place with Halal')).toBeVisible();
    await expect(page.locator('text=Place without Halal')).not.toBeVisible();
  });

  test('combines multiple filters with AND logic', async ({ page, context }) => {
    await context.setGeolocation({ latitude: 1.3521, longitude: 103.8198 });
    
    await createPlace(page, {
      name: 'Perfect Match',
      categories: ['Thai'],
      price: 'low',
      lat: 1.3525,
      lng: 103.8200,
      dishes: [{ name: 'Dish', tags: ['Halal'] }]
    });
    
    await createPlace(page, {
      name: 'Wrong Price',
      categories: ['Thai'],
      price: 'high',
      lat: 1.3525,
      lng: 103.8200,
      dishes: [{ name: 'Dish', tags: ['Halal'] }]
    });
    
    await page.check('input[value="thai"]');
    await page.check('input[value="halal"]');
    await page.check('input[value="near"]');
    await page.check('input[value="low"]');
    
    await expect(page.locator('text=/1 place matches/i')).toBeVisible();
  });

  test('disables pick button when no matches', async ({ page }) => {
    await createPlace(page, { name: 'Thai Place', categories: ['Thai'] });
    
    await page.check('input[value="italian"]');
    
    const button = page.locator('button:has-text("Pick for Me!")');
    await expect(button).toBeDisabled();
    await expect(page.locator('text=/0 places/i')).toBeVisible();
  });

  test('clear all filters button works', async ({ page }) => {
    await createPlace(page, { name: 'Place' });
    
    await page.check('input[value="thai"]');
    await page.check('input[value="low"]');
    
    await page.click('button:has-text("Clear All Filters")');
    
    await expect(page.locator('input[value="thai"]')).not.toBeChecked();
    await expect(page.locator('input[value="low"]')).not.toBeChecked();
  });

  test('mobile: filter checkboxes have adequate touch targets', async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 667 });
    
    const checkbox = page.locator('input[type="checkbox"]').first();
    const box = await checkbox.boundingBox();
    
    expect(box?.width).toBeGreaterThanOrEqual(20);
    expect(box?.height).toBeGreaterThanOrEqual(20);
  });

  test('mobile: filter labels have adequate touch targets', async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 667 });
    
    const label = page.locator('.filter-section label').first();
    const box = await label.boundingBox();
    
    expect(box?.height).toBeGreaterThanOrEqual(48);
  });

  test('distance filter excludes places without coordinates', async ({ page, context }) => {
    await context.setGeolocation({ latitude: 1.3521, longitude: 103.8198 });
    
    await createPlace(page, {
      name: 'With Coords',
      lat: 1.3525,
      lng: 103.8200
    });
    
    await createPlace(page, {
      name: 'Without Coords'
      // No lat/lng
    });
    
    await expect(page.locator('text=/2 places/i')).toBeVisible();
    
    await page.check('input[value="near"]');
    
    await expect(page.locator('text=/1 place matches/i')).toBeVisible();
    await expect(page.locator('text=With Coords')).toBeVisible();
    await expect(page.locator('text=Without Coords')).not.toBeVisible();
  });
});
```

## Out of Scope

1. **Complex Filter UI** - No advanced dropdowns or range sliders
2. **Saved Filter Presets** - No ability to save filter combinations
3. **Filter History** - No tracking of past filter selections
4. **Geographic Boundaries** - No polygon/radius drawing on maps
5. **Price Range Slider** - Only discrete Low/Med/High levels
6. **Custom Distance Thresholds** - Fixed 2km/5km boundaries
7. **Weight/Priority Filters** - All filters have equal importance
8. **Negative Filters** - No "exclude" logic (only "include")

## Success Metrics

### Usage Metrics
- [ ] 70%+ of random picks use at least one filter
- [ ] Average 2-3 filter types used per pick
- [ ] Category filter most used (80%+ of picks)
- [ ] Tag filter used 40%+ of time
- [ ] Distance filter used 50%+ of time (when location enabled)

### Performance Metrics
- [ ] Filter count updates in < 300ms average
- [ ] Client-side filtering handles 100+ places smoothly
- [ ] No frame drops when toggling filters
- [ ] Debounced API calls reduce server load by 70%

### User Experience Metrics
- [ ] < 5% of picks result in "no matches"
- [ ] Users adjust filters 1-3 times before picking
- [ ] Clear All button used in 20% of sessions
- [ ] 90%+ of users understand filter counter

### Accuracy Metrics
- [ ] Filter count matches actual results 100% of time
- [ ] AND logic works correctly across all filter types
- [ ] OR logic works correctly within each filter type
- [ ] Tag filtering correctly checks all dishes

---

**Version:** 1.0
**Last Updated:** February 9, 2026
**Dependencies:** Places (PRP-01), Categories (PRP-02), Dishes (PRP-03), Tags (PRP-04), Distance Calculation (PRP-07), Price Levels (PRP-08)
**Related PRPs:** PRP-05 (Random Picker), PRP-11 (Search), PRP-12 (Mobile Optimization)
