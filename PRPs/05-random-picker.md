# PRP-05: Random Picker (Core Feature)

## Feature Overview

The Random Picker is **the primary feature** of EatWhatLeh - it solves the "What should we eat?" problem by making a fair, unbiased random selection from the user's saved places. The picker supports comprehensive filtering by categories (cuisine), tags (dietary needs), distance (GPS-based), and price level. This is the feature that everything else in the app serves to support.

**Key Capabilities:**
- Random selection from ALL user's places (no filters)
- Filter-based selection with AND logic across filter types
- OR logic within each filter type (Thai OR Japanese)
- Visual results display with full place details and available dishes
- Group decision facilitation through fairness
- Mobile-optimized "Pick for Me!" button

## User Stories

### Primary Users
1. **Indecisive Group** - Friends/colleagues who can't decide where to eat
2. **Spontaneous Diner** - Someone who wants a surprise meal choice
3. **Fair Facilitator** - Person who wants unbiased decision-making

### User Stories

**As an indecisive group**, we want to:
- Let an app randomly decide where to eat
- Apply filters everyone agrees on (Halal + Near + Low price)
- Trust that the selection is truly random and fair
- See all relevant details to confirm the choice
- Make quick decisions without arguments

**As a spontaneous diner**, I want to:
- Hit one button and get a random place
- Be surprised by what I'll eat today
- Discover places I haven't been to in a while
- Have fun with unpredictability

**As a fair facilitator**, I want to:
- Remove bias from decision-making
- Ensure equal consideration for all options
- Use filters to meet group constraints
- Show the result to build consensus
- Avoid "always going to the same place"

## User Flow

### Basic Random Pick (No Filters)

```
1. User opens EatWhatLeh main page
2. User sees large "Pick for Me!" button
3. No filters selected (default state)
4. User clicks "Pick for Me!"
5. Button shows loading state (spinning animation)
6. API GET /api/places/random called
7. Server selects random place from all user's places
8. Result displayed prominently:
   - Place name (large, bold)
   - Address with map link
   - Category badges
   - Price level
   - Distance (if available)
   - All dishes with tags
   - Notes
9. Celebration animation/confetti (optional)
10. User can:
    - Accept and go to the place
    - Pick again for different result
    - View dishes to decide what to order
```

### Filtered Random Pick (Typical Use Case)

```
1. Group discusses preferences:
   - "I want Thai or Japanese food"
   - "It needs to be Halal"
   - "Somewhere nearby"
   - "Budget-friendly"

2. User applies filters:
   - Checks: Thai, Japanese (category filter)
   - Checks: Halal (tag filter)
   - Checks: Near (distance filter)
   - Checks: Low (price filter)

3. UI shows: "5 places match your filters"

4. User clicks "Pick for Me!"

5. API called with filter parameters:
   GET /api/places/random?categories=thai,japanese&tags=halal&distance=near&price=low

6. Server logic:
   - Gets all places with (Thai OR Japanese) categories
   - Filters to places with at least one Halal dish
   - Filters to places within 2km (Near)
   - Filters to Low price level
   - Randomly selects one from remaining places

7. Result displayed with all details

8. Group confirms: "Perfect! Let's go!"
```

### No Matching Places

```
1. User applies very restrictive filters:
   - Italian + Japanese + Halal + Far + High price

2. UI shows: "0 places match your filters"

3. "Pick for Me!" button disabled/grayed out

4. Helpful message:
   "Try removing some filters or add more places to your list"

5. User adjusts filters until matches appear
```

## Technical Requirements

### API Endpoint

#### GET /api/places/random
**Purpose:** Randomly select ONE place matching all filter criteria

**Query Parameters** (all optional):
```typescript
{
  categories?: string[],    // Category IDs, comma-separated
  tags?: string[],          // Tag IDs, comma-separated
  distance?: string[],      // 'near', 'medium', 'far', comma-separated
  price?: string[],         // 'low', 'medium', 'high', comma-separated
  user_lat?: number,        // Required if distance filter used
  user_lng?: number         // Required if distance filter used
}
```

**Response:**
```typescript
{
  place: PlaceWithCategoriesAndDishes | null,
  // null if no matches
}

interface PlaceWithCategoriesAndDishes extends PlaceWithCategories {
  dishes: DishWithTags[]
}
```

**Status Codes:**
- 200: Success (place may be null if no matches)
- 400: Invalid filter parameters
- 401: Not authenticated
- 500: Server error

### Filtering Algorithm

```typescript
// api/places/random/route.ts
export async function GET(request: NextRequest) {
  const session = await getSession();
  if (!session) return NextResponse.json({ error: 'Not authenticated' }, { status: 401 });

  const { searchParams } = new URL(request.url);
  
  // Parse filters
  const categoryIds = searchParams.get('categories')?.split(',').map(Number) || [];
  const tagIds = searchParams.get('tags')?.split(',').map(Number) || [];
  const distanceFilters = searchParams.get('distance')?.split(',') || [];
  const priceFilters = searchParams.get('price')?.split(',') || [];
  const userLat = searchParams.get('user_lat') ? parseFloat(searchParams.get('user_lat')!) : null;
  const userLng = searchParams.get('user_lng') ? parseFloat(searchParams.get('user_lng')!) : null;

  // Start with all user's places
  let places = placeDB.getAll(session.userId);

  // FILTER 1: Categories (OR logic within)
  if (categoryIds.length > 0) {
    places = places.filter(place => 
      place.categories.some(cat => categoryIds.includes(cat.id))
    );
  }

  // FILTER 2: Tags (dish-level, OR logic within)
  if (tagIds.length > 0) {
    places = places.filter(place => {
      const dishes = dishDB.getAllForPlace(place.id);
      return dishes.some(dish => 
        dish.tags.some(tag => tagIds.includes(tag.id))
      );
    });
  }

  // FILTER 3: Distance (requires coordinates and user location)
  if (distanceFilters.length > 0 && userLat && userLng) {
    places = places.filter(place => {
      if (!place.lat || !place.lng) return false;
      
      const distance = calculateDistance(userLat, userLng, place.lat, place.lng);
      
      if (distanceFilters.includes('near') && distance < 2) return true;
      if (distanceFilters.includes('medium') && distance >= 2 && distance <= 5) return true;
      if (distanceFilters.includes('far') && distance > 5) return true;
      
      return false;
    });
  }

  // FILTER 4: Price (OR logic within)
  if (priceFilters.length > 0) {
    places = places.filter(place => priceFilters.includes(place.price_level));
  }

  // If no matches, return null
  if (places.length === 0) {
    return NextResponse.json({ place: null });
  }

  // RANDOM SELECTION
  const randomIndex = Math.floor(Math.random() * places.length);
  const selectedPlace = places[randomIndex];

  // Get full details including dishes
  const dishes = dishDB.getAllForPlace(selectedPlace.id);

  return NextResponse.json({
    place: {
      ...selectedPlace,
      dishes
    }
  });
}

// Haversine formula for distance calculation
function calculateDistance(lat1: number, lng1: number, lat2: number, lng2: number): number {
  const R = 6371; // Earth's radius in km
  const dLat = toRad(lat2 - lat1);
  const dLng = toRad(lng2 - lng1);
  
  const a = Math.sin(dLat / 2) * Math.sin(dLat / 2) +
            Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) *
            Math.sin(dLng / 2) * Math.sin(dLng / 2);
  
  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
  return R * c;
}

function toRad(degrees: number): number {
  return degrees * (Math.PI / 180);
}
```

### Filter Logic Summary

**Combining Filters (AND logic):**
- Place must satisfy ALL active filter types
- Example: (Thai OR Japanese) AND (Has Halal dish) AND (Near) AND (Low price)

**Within Filter Type (OR logic):**
- Thai OR Japanese (either category)
- Halal OR Vegan (place has dish with either tag)
- Near OR Medium (either distance range)
- Low OR Medium (either price level)

**Category Filter:**
- Place must have at least ONE matching category
- `place.categories.some(cat => categoryIds.includes(cat.id))`

**Tag Filter (Dish-Level):**
- Place must have at least ONE dish with at least ONE matching tag
- Filters at dish level, not place level
- `dishes.some(dish => dish.tags.some(tag => tagIds.includes(tag.id)))`

**Distance Filter:**
- Requires: place has lat/lng AND user provides location
- Places without coordinates excluded when distance filter active
- Near: <2km, Medium: 2-5km, Far: >5km

**Price Filter:**
- Simple direct match against place.price_level
- `priceFilters.includes(place.price_level)`

## UI Components

### Pick Button (Mobile-Optimized)

```tsx
function RandomPickerButton({
  matchingPlacesCount,
  filters,
  onPick
}: {
  matchingPlacesCount: number;
  filters: FilterState;
  onPick: (place: PlaceWithCategoriesAndDishes | null) => void;
}) {
  const [isLoading, setIsLoading] = useState(false);

  const handleClick = async () => {
    setIsLoading(true);
    
    // Build query params
    const params = new URLSearchParams();
    if (filters.categories.length) params.set('categories', filters.categories.join(','));
    if (filters.tags.length) params.set('tags', filters.tags.join(','));
    if (filters.distance.length && filters.userLocation) {
      params.set('distance', filters.distance.join(','));
      params.set('user_lat', filters.userLocation.lat.toString());
      params.set('user_lng', filters.userLocation.lng.toString());
    }
    if (filters.price.length) params.set('price', filters.price.join(','));

    const res = await fetch(`/api/places/random?${params}`);
    const data = await res.json();
    
    setIsLoading(false);
    onPick(data.place);
  };

  const isDisabled = matchingPlacesCount === 0;

  return (
    <div className="text-center">
      <button
        onClick={handleClick}
        disabled={isDisabled || isLoading}
        className={`
          w-full max-w-md px-8 py-6 rounded-lg text-2xl font-bold
          transition-all transform
          ${isDisabled 
            ? 'bg-gray-300 text-gray-500 cursor-not-allowed' 
            : 'bg-blue-600 text-white hover:bg-blue-700 hover:scale-105 active:scale-95'
          }
          ${isLoading ? 'animate-pulse' : ''}
          min-h-[88px] touch-manipulation
        `}
        style={{ minWidth: '280px', minHeight: '88px' }} // Mobile touch target
      >
        {isLoading ? (
          <div className="flex items-center justify-center gap-3">
            <div className="animate-spin rounded-full h-8 w-8 border-4 border-white border-t-transparent" />
            <span>Picking...</span>
          </div>
        ) : (
          '🍽️ Pick for Me!'
        )}
      </button>
      
      <p className="mt-3 text-sm text-gray-600">
        {matchingPlacesCount === 0 
          ? 'No places match your filters' 
          : `${matchingPlacesCount} place${matchingPlacesCount === 1 ? '' : 's'} available`
        }
      </p>
    </div>
  );
}
```

### Result Display

```tsx
function RandomPickResult({
  result,
  onPickAgain
}: {
  result: PlaceWithCategoriesAndDishes;
  onPickAgain: () => void;
}) {
  return (
    <div className="fixed inset-0 bg-black bg-opacity-70 flex items-center justify-center p-4 z-50 animate-fade-in">
      <div className="bg-white rounded-lg max-w-2xl w-full p-6 max-h-[90vh] overflow-y-auto">
        {/* Celebration header */}
        <div className="text-center mb-6">
          <div className="text-6xl mb-2">🎉</div>
          <h2 className="text-3xl font-bold text-blue-600">You're Going To...</h2>
        </div>

        {/* Place details */}
        <div className="border-t border-b py-6 mb-6">
          <h3 className="text-4xl font-bold mb-3">{result.name}</h3>
          
          {result.address && (
            <p className="text-lg text-gray-700 mb-3 flex items-center gap-2">
              📍 {result.address}
              {result.lat && result.lng && (
                <a
                  href={`https://www.google.com/maps?q=${result.lat},${result.lng}`}
                  target="_blank"
                  rel="noopener noreferrer"
                  className="text-blue-600 hover:underline"
                >
                  (Map)
                </a>
              )}
            </p>
          )}

          <div className="flex flex-wrap gap-3 mb-3">
            {result.categories.map(cat => (
              <CategoryBadge key={cat.id} category={cat} />
            ))}
          </div>

          <div className="flex gap-4 text-lg">
            <span>{getPriceSymbols(result.price_level)}</span>
            {result.lat && result.lng && window.userLocation && (
              <span className="text-gray-600">
                {calculateDistance(
                  window.userLocation.lat,
                  window.userLocation.lng,
                  result.lat,
                  result.lng
                ).toFixed(1)}km away
              </span>
            )}
          </div>

          {result.notes && (
            <p className="mt-3 text-gray-700 italic">"{result.notes}"</p>
          )}
        </div>

        {/* Dishes */}
        {result.dishes.length > 0 && (
          <div className="mb-6">
            <h4 className="text-xl font-semibold mb-3">Available Dishes</h4>
            <div className="space-y-2">
              {result.dishes.map(dish => (
                <div key={dish.id} className="border rounded p-3">
                  <div className="font-medium">{dish.name}</div>
                  {dish.description && (
                    <p className="text-sm text-gray-600 mt-1">{dish.description}</p>
                  )}
                  {dish.tags.length > 0 && (
                    <div className="flex flex-wrap gap-1 mt-2">
                      {dish.tags.map(tag => (
                        <TagBadge key={tag.id} tag={tag} />
                      ))}
                    </div>
                  )}
                </div>
              ))}
            </div>
          </div>
        )}

        {/* Actions */}
        <div className="flex gap-3">
          <button
            onClick={onPickAgain}
            className="flex-1 px-6 py-3 border-2 border-blue-600 text-blue-600 rounded-lg font-semibold hover:bg-blue-50"
          >
            🔄 Pick Again
          </button>
          <button
            onClick={() => {/* close modal */}}
            className="flex-1 px-6 py-3 bg-blue-600 text-white rounded-lg font-semibold hover:bg-blue-700"
          >
            ✅ Let's Go!
          </button>
        </div>
      </div>
    </div>
  );
}
```

## Edge Cases

1. **No Places in Database**
   - User has 0 places
   - Handling: Show "Add your first place to start using the picker!"

2. **All Filters Applied, Zero Matches**
   - Filters too restrictive
   - Handling: Disable button, suggest removing filters

3. **Distance Filter Without User Location**
   - Permission denied or unavailable
   - Handling: Ignore distance filter, show warning

4. **Places Without Coordinates**
   - Distance filter excludes them
   - Handling: Expected behavior, suggest adding coordinates

5. **Tag Filter With No Tagged Dishes**
   - Place has dishes but none are tagged
   - Handling: Excluded from results (intended)

6. **Rapid Repeated Clicks**
   - User spams "Pick for Me!" button
   - Handling: Disable during loading, debounce

7. **Same Place Picked Twice**
   - Random selection might repeat
   - Handling: This is expected random behavior, allow

8. **Filter State Persists Across Sessions**
   - User closes tab, reopens
   - Handling: Clear filters on page load (or persist to localStorage)

## Acceptance Criteria

### Random Selection
- [ ] Truly random selection using Math.random()
- [ ] Equal probability for all matching places
- [ ] Selection works with 0 filters (all places)
- [ ] Selection works with combined filters

### Filter Logic
- [ ] Category filter: OR within, AND across
- [ ] Tag filter: Dish-level, OR within, AND across
- [ ] Distance filter requires coordinates and user location
- [ ] Price filter: simple inclusion match
- [ ] Combined filters use AND logic between types

### User Experience
- [ ] Button disabled when 0 matches
- [ ] Loading state during API call
- [ ] Result displays all relevant information
- [ ] "Pick Again" allows immediate re-pick
- [ ] Touch target 88x88px minimum (mobile)

### Performance
- [ ] API response < 500ms for 100 places
- [ ] No lag on filter changes
- [ ] Smooth animations on mobile

### Mobile Optimization
- [ ] Large, thumb-friendly button
- [ ] Full-screen result modal
- [ ] Swipe-friendly dish list
- [ ] Works on iOS Safari and Chrome Mobile

## Testing Requirements

### E2E Tests (Playwright)

```typescript
test.describe('Random Picker', () => {
  test('picks random place with no filters', async ({ page }) => {
    await helpers.createPlace(page, { name: 'Place 1' });
    await helpers.createPlace(page, { name: 'Place 2' });
    
    await page.click('button:has-text("Pick for Me!")');
    
    await expect(page.locator('text=/Place [12]/')).toBeVisible();
  });

  test('filters by category', async ({ page }) => {
    await helpers.createPlace(page, { name: 'Thai Place', categories: ['Thai'] });
    await helpers.createPlace(page, { name: 'Italian Place', categories: ['Italian'] });
    
    await page.check('input[type="checkbox"][value="thai"]');
    await page.click('button:has-text("Pick for Me!")');
    
    await expect(page.locator('text=Thai Place')).toBeVisible();
    await expect(page.locator('text=Italian Place')).not.toBeVisible();
  });

  test('filters by dish tags', async ({ page }) => {
    await helpers.createPlaceWithDish(page, {
      placeName: 'Halal Restaurant',
      dishName: 'Dish',
      tags: ['Halal']
    });
    await helpers.createPlaceWithDish(page, {
      placeName: 'Regular Restaurant',
      dishName: 'Dish',
      tags: []
    });
    
    await page.check('input[type="checkbox"][value="halal"]');
    await page.click('button:has-text("Pick for Me!")');
    
    await expect(page.locator('text=Halal Restaurant')).toBeVisible();
  });

  test('disables button when no matches', async ({ page }) => {
    await helpers.createPlace(page, { name: 'Place', categories: ['Thai'] });
    
    await page.check('input[type="checkbox"][value="italian"]');
    
    const button = page.locator('button:has-text("Pick for Me!")');
    await expect(button).toBeDisabled();
    await expect(page.locator('text=0 places')).toBeVisible();
  });

  test('combines multiple filters with AND logic', async ({ page, context }) => {
    await context.setGeolocation({ latitude: 1.3521, longitude: 103.8198 });
    
    await helpers.createPlaceWithDish(page, {
      placeName: 'Perfect Match',
      categories: ['Thai'],
      price: 'low',
      lat: 1.3525,
      lng: 103.8200,
      dishName: 'Dish',
      tags: ['Halal']
    });
    
    await helpers.createPlace(page, {
      name: 'Wrong Category',
      categories: ['Italian'],
      price: 'low'
    });
    
    await page.check('input[value="thai"]');
    await page.check('input[value="halal"]');
    await page.check('input[value="near"]');
    await page.check('input[value="low"]');
    
    await page.click('button:has-text("Pick for Me!")');
    
    await expect(page.locator('text=Perfect Match')).toBeVisible();
  });

  test('mobile: button has adequate touch target', async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 667 });
    await helpers.createPlace(page, { name: 'Place' });
    
    const button = page.locator('button:has-text("Pick for Me!")');
    const box = await button.boundingBox();
    
    expect(box?.width).toBeGreaterThanOrEqual(280);
    expect(box?.height).toBeGreaterThanOrEqual(88);
  });
});
```

## Out of Scope

1. **History/Favorites** - No tracking of previous picks
2. **Weights/Probabilities** - Truly equal random, no custom weighting
3. **Exclusions** - No "don't pick this again" feature
4. **Group Voting** - No collaborative filtering
5. **Scheduled Picking** - No automated daily picks

## Success Metrics

### Usage Metrics
- [ ] 80%+ of users use random picker at least once per session
- [ ] Average 3-5 picks per session
- [ ] 50%+ of picks use at least one filter
- [ ] 30%+ of picks use multiple filter types

### Performance Metrics
- [ ] Random selection < 500ms response time
- [ ] Filter calculation < 100ms for 1000 places
- [ ] Smooth animation 60fps on mobile

### User Satisfaction
- [ ] 90%+ feel selection is fair/unbiased
- [ ] 70%+ accept first pick result
- [ ] < 10% report broken filtering

---

**Version:** 1.0
**Last Updated:** February 9, 2026
**Dependencies:** Places (PRP-01), Categories (PRP-02), Dishes (PRP-03), Tags (PRP-04)
**Related PRPs:** PRP-06 (Filtering), PRP-07 (Distance), PRP-08 (Price), PRP-12 (Mobile)
