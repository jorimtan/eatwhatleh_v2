# PRP-11: Search Functionality

## Feature Overview

Search Functionality provides real-time text-based filtering across places, enabling users to quickly find specific locations, dishes, or addresses without scrolling through long lists. The feature uses client-side search for instant responsiveness, supports partial and case-insensitive matching, and integrates seamlessly with the existing filter system for powerful combined queries.

**Key Capabilities:**
- Real-time search-as-you-type
- Search across place names, addresses, and notes
- Dish name and description search (place-level results)
- Case-insensitive partial matching
- Client-side performance (no API calls)
- Integration with category/tag/distance/price filters
- Visual highlighting of matches
- Mobile-optimized input field

## User Stories

### Primary Users
1. **Quick Finder** - Someone looking for a specific known place
2. **Cuisine Seeker** - User searching for dish types
3. **Location Hunter** - Person searching by address/area
4. **Memory Refresher** - User who remembered a keyword from notes

### User Stories

**As a quick finder**, I want to:
- Type a few letters and see matching places instantly
- Find "Thai Express" by typing "thai"
- Filter 100 places down to 3 relevant ones
- Avoid scrolling through entire list
- Clear search easily to see all places

**As a cuisine seeker**, I want to:
- Search "burger" to find all burger places
- Search "pad thai" to find places serving it
- See which dishes match my search
- Discover new dishes I forgot about
- Combine search with Halal filter

**As a location hunter**, I want to:
- Search "orchard" for places on Orchard Road
- Search "bugis" for my work area places
- Find places near landmarks
- Filter by neighborhood names
- Plan meals by location

**As a memory refresher**, I want to:
- Search notes: "best coffee" finds my coffee note
- Search "cheap" finds budget recommendations
- Recall places by unique features
- Find places by partial info
- Refresh memory of saved places

## User Flow

### Basic Search (Finding Known Place)

```
1. User opens main page with 50 places visible
2. User knows they want "Thai Express"
3. Types into search bar: "t"
4. List filters in real-time:
   - Thai Express
   - Tom Yum Thai
   - Italian Bistro (contains 't')
   - Turkish Kebab
   - ... (15 results)
5. Types: "th"
6. List updates instantly:
   - Thai Express
   - Tom Yum Thai
   - ... (8 results)
7. Types: "thai"
8. List shows only:
   - Thai Express
   - Tom Yum Thai
9. User finds place, stops typing
10. Clicks to view details
```

### Dish-Level Search

```
Scenario: "Where can I get pad thai?"

1. User types: "pad"
2. Search checks:
   a) Place names containing "pad"
   b) Dish names containing "pad"
   c) Dish descriptions containing "pad"
3. Results show places with:
   - Place: "Pad Thai House" (name match)
   - Place: "Thai Express" (has dish "Pad Thai")
   - Place: "Asian Fusion" (has dish "Pad See Ew")
4. Dish names highlighted on expanded cards
5. User sees 3 places where they can get pad thai
```

### Search + Filters Combined

```
Scenario: "Halal burger within 2km"

1. User checks "Halal" tag filter
2. Places list: 15 halal places
3. User checks "Near" distance filter
4. Places list: 8 halal nearby places
5. User types search: "burger"
6. Places list: 2 places
   - "Burger King" (halal + near + name match)
   - "Grill House" (halal + near + has "Beef Burger" dish)
7. Perfect results for specific query
8. User clicks "Pick for Me!" (random from 2)
```

### Address/Location Search

```
Scenario: "What do I have near Somerset?"

1. User types: "somerset"
2. Search matches addresses containing "somerset"
3. Results:
   - Thai Express - 123 Somerset Rd
   - Italian Bistro - 456 Somerset Mall
   - Cafe Latte - Somerset MRT, Level 2
4. All places in Somerset area shown
5. User applies price filter for lunch budget
6. 2 places remain
```

### Clearing Search

```
1. User has active search: "thai"
2. Only 3 places visible
3. User clicks "×" clear button in search bar
4. Search clears
5. All 50 places reappear
6. Active filters still applied
7. Quick return to full list
```

### Search with No Results

```
1. User types: "mexican"
2. No places match
3. Message displays:
   "No places found for 'mexican'"
   Suggestions:
   - "Check spelling"
   - "Try different keywords"
   - "Clear filters"
   - "Add new places"
4. User tries: "mex"
5. Still no results
6. Clears search, adds "Mexican Cantina" place
```

## Technical Requirements

### Search Algorithm

```typescript
// lib/search.ts
export interface SearchablePlace extends PlaceWithCategoriesAndDishes {
  searchString: string;  // Pre-computed search content
}

/**
 * Prepare place for searching by creating searchString
 */
export function prepareSearchablePlace(place: PlaceWithCategoriesAndDishes): SearchablePlace {
  const parts: string[] = [
    place.name,
    place.address || '',
    place.notes || '',
    ...place.dishes.map(d => d.name),
    ...place.dishes.map(d => d.description || '')
  ];
  
  const searchString = parts
    .join(' ')
    .toLowerCase()
    .trim();
  
  return {
    ...place,
    searchString
  };
}

/**
 * Search places by query string
 */
export function searchPlaces(
  places: SearchablePlace[],
  query: string
): SearchablePlace[] {
  if (!query || query.trim() === '') {
    return places;
  }
  
  const searchTerm = query.toLowerCase().trim();
  
  return places.filter(place => 
    place.searchString.includes(searchTerm)
  );
}

/**
 * Highlight matching text in string
 */
export function highlightMatch(text: string, query: string): string {
  if (!query) return text;
  
  const regex = new RegExp(`(${escapeRegex(query)})`, 'gi');
  return text.replace(regex, '<mark>$1</mark>');
}

function escapeRegex(str: string): string {
  return str.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
}

/**
 * Get match context (for showing where match occurred)
 */
export function getMatchContext(
  place: PlaceWithCategoriesAndDishes,
  query: string
): { type: 'name' | 'address' | 'notes' | 'dish'; text: string } | null {
  const q = query.toLowerCase();
  
  if (place.name.toLowerCase().includes(q)) {
    return { type: 'name', text: place.name };
  }
  
  if (place.address?.toLowerCase().includes(q)) {
    return { type: 'address', text: place.address };
  }
  
  if (place.notes?.toLowerCase().includes(q)) {
    return { type: 'notes', text: place.notes };
  }
  
  const matchingDish = place.dishes.find(d => 
    d.name.toLowerCase().includes(q) ||
    d.description?.toLowerCase().includes(q)
  );
  
  if (matchingDish) {
    return { type: 'dish', text: matchingDish.name };
  }
  
  return null;
}
```

### TypeScript Types

```typescript
// lib/search.ts
export interface SearchState {
  query: string;
  results: SearchablePlace[];
  resultCount: number;
  isSearching: boolean;
}

export interface SearchOptions {
  caseSensitive?: boolean;  // Default false
  exactMatch?: boolean;     // Default false
  fields?: ('name' | 'address' | 'notes' | 'dishes')[];  // Default all
}
```

### Client-Side Implementation

```typescript
// app/page.tsx
import { useState, useMemo, useEffect } from 'react';
import { searchPlaces, prepareSearchablePlace, type SearchablePlace } from '@/lib/search';

const [searchQuery, setSearchQuery] = useState('');
const [places, setPlaces] = useState<PlaceWithCategoriesAndDishes[]>([]);

// Prepare places for searching (memoize to avoid recomputation)
const searchablePlaces = useMemo(() => 
  places.map(prepareSearchablePlace),
  [places]
);

// Apply search (client-side, instant)
const searchResults = useMemo(() => 
  searchPlaces(searchablePlaces, searchQuery),
  [searchablePlaces, searchQuery]
);

// Combine search with existing filters
const filteredAndSearchedPlaces = useMemo(() => {
  // First apply filters (category, tag, distance, price)
  let filtered = applyFilters(searchablePlaces, filters);
  
  // Then apply search
  if (searchQuery) {
    filtered = searchPlaces(filtered, searchQuery);
  }
  
  return filtered;
}, [searchablePlaces, filters, searchQuery]);

// Debounce search for performance (optional)
const [debouncedQuery, setDebouncedQuery] = useState('');

useEffect(() => {
  const timer = setTimeout(() => {
    setDebouncedQuery(searchQuery);
  }, 150);  // 150ms debounce
  
  return () => clearTimeout(timer);
}, [searchQuery]);
```

### No API Changes Required

Search is entirely client-side. No new API endpoints needed.

```typescript
// Existing GET /api/places already returns all data needed
// Search happens in browser for instant feedback
```

## UI Components

### Search Bar

```tsx
// components/SearchBar.tsx
interface SearchBarProps {
  value: string;
  onChange: (value: string) => void;
  placeholder?: string;
  resultCount?: number;
}

export function SearchBar({ value, onChange, placeholder = 'Search places...', resultCount }: SearchBarProps) {
  return (
    <div className="search-bar relative">
      <div className="relative">
        <input
          type="search"
          value={value}
          onChange={(e) => onChange(e.target.value)}
          placeholder={placeholder}
          className="w-full pl-12 pr-10 py-3 border rounded-lg focus:ring-2 focus:ring-blue-500 text-base"
          style={{ fontSize: '16px' }}  // Prevent iOS zoom
        />
        
        {/* Search Icon */}
        <span className="absolute left-4 top-1/2 -translate-y-1/2 text-gray-400 text-xl">
          🔍
        </span>
        
        {/* Clear Button */}
        {value && (
          <button
            onClick={() => onChange('')}
            className="absolute right-3 top-1/2 -translate-y-1/2 text-gray-400 hover:text-gray-600 text-xl"
            aria-label="Clear search"
          >
            ✕
          </button>
        )}
      </div>
      
      {/* Result Count */}
      {value && resultCount !== undefined && (
        <p className="text-sm text-gray-600 dark:text-gray-400 mt-2">
          {resultCount === 0 ? 'No places found' : `${resultCount} ${resultCount === 1 ? 'place' : 'places'} found`}
        </p>
      )}
    </div>
  );
}
```

### Place Card with Highlighted Matches

```tsx
// components/PlaceCardWithHighlight.tsx
import { highlightMatch, getMatchContext } from '@/lib/search';

interface PlaceCardWithHighlightProps {
  place: PlaceWithCategoriesAndDishes;
  searchQuery: string;
}

export function PlaceCardWithHighlight({ place, searchQuery }: PlaceCardWithHighlightProps) {
  const matchContext = getMatchContext(place, searchQuery);
  
  return (
    <div className="place-card border rounded-lg p-4">
      {/* Place Name (with highlight if matches) */}
      <h3 
        className="text-xl font-bold"
        dangerouslySetInnerHTML={{ 
          __html: searchQuery ? highlightMatch(place.name, searchQuery) : place.name 
        }}
      />
      
      {/* Address (with highlight) */}
      {place.address && (
        <p 
          className="text-gray-600 dark:text-gray-400"
          dangerouslySetInnerHTML={{ 
            __html: searchQuery ? highlightMatch(place.address, searchQuery) : place.address 
          }}
        />
      )}
      
      {/* Match Context Badge */}
      {matchContext && matchContext.type !== 'name' && (
        <div className="mt-2 inline-block px-2 py-1 bg-yellow-100 dark:bg-yellow-900/20 text-yellow-800 dark:text-yellow-200 text-xs rounded">
          Match in {matchContext.type}: "{matchContext.text.substring(0, 30)}..."
        </div>
      )}
      
      {/* Rest of place card... */}
    </div>
  );
}
```

### Search Integration with Main Page

```tsx
// app/page.tsx
<div className="main-container p-4">
  {/* Search Bar at Top */}
  <SearchBar
    value={searchQuery}
    onChange={setSearchQuery}
    placeholder="Search places, dishes, addresses..."
    resultCount={filteredAndSearchedPlaces.length}
  />
  
  {/* Filters Section */}
  <FilterPanel filters={filters} onFilterChange={setFilters} />
  
  {/* Results Count */}
  <div className="my-4 text-center text-sm text-gray-600">
    {searchQuery && filters.active && (
      <span>
        {filteredAndSearchedPlaces.length} places match search and filters
      </span>
    )}
    {searchQuery && !filters.active && (
      <span>
        {filteredAndSearchedPlaces.length} places match search
      </span>
    )}
    {!searchQuery && filters.active && (
      <span>
        {filteredAndSearchedPlaces.length} places match filters
      </span>
    )}
  </div>
  
  {/* Places List */}
  {filteredAndSearchedPlaces.length === 0 ? (
    <NoResultsMessage 
      hasSearch={!!searchQuery} 
      hasFilters={filters.active}
      onClearSearch={() => setSearchQuery('')}
      onClearFilters={clearFilters}
    />
  ) : (
    filteredAndSearchedPlaces.map(place => (
      <PlaceCardWithHighlight
        key={place.id}
        place={place}
        searchQuery={searchQuery}
      />
    ))
  )}
</div>
```

### No Results Message

```tsx
// components/NoResultsMessage.tsx
interface NoResultsMessageProps {
  hasSearch: boolean;
  hasFilters: boolean;
  onClearSearch: () => void;
  onClearFilters: () => void;
}

export function NoResultsMessage({ hasSearch, hasFilters, onClearSearch, onClearFilters }: NoResultsMessageProps) {
  return (
    <div className="no-results text-center py-12">
      <div className="text-6xl mb-4">🔍</div>
      <h3 className="text-xl font-bold mb-2">No places found</h3>
      
      {hasSearch && hasFilters && (
        <>
          <p className="text-gray-600 dark:text-gray-400 mb-4">
            Try adjusting your search or removing some filters
          </p>
          <div className="space-x-3">
            <button onClick={onClearSearch} className="px-4 py-2 border rounded hover:bg-gray-50">
              Clear Search
            </button>
            <button onClick={onClearFilters} className="px-4 py-2 border rounded hover:bg-gray-50">
              Clear Filters
            </button>
          </div>
        </>
      )}
      
      {hasSearch && !hasFilters && (
        <>
          <p className="text-gray-600 dark:text-gray-400 mb-4">
            No places match your search. Try different keywords.
          </p>
          <button onClick={onClearSearch} className="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
            Clear Search
          </button>
        </>
      )}
      
      {!hasSearch && hasFilters && (
        <>
          <p className="text-gray-600 dark:text-gray-400 mb-4">
            No places match your filters. Try removing some.
          </p>
          <button onClick={onClearFilters} className="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
            Clear Filters
          </button>
        </>
      )}
    </div>
  );
}
```

### Mobile Optimization

```css
/* Search input optimization for mobile */
.search-bar input {
  font-size: 16px;  /* Prevents iOS zoom on focus */
  -webkit-appearance: none;  /* Remove iOS styling */
  touch-action: manipulation;
}

/* Clear button touch target */
.search-bar button {
  min-width: 44px;
  min-height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Search results on mobile */
@media (max-width: 640px) {
  .search-bar {
    position: sticky;
    top: 0;
    z-index: 10;
    background: white;
    padding: 0.5rem;
    margin: -0.5rem;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  }
}

/* Highlight styling */
mark {
  background-color: #fef08a;  /* Yellow highlight */
  color: inherit;
  padding: 0 2px;
  border-radius: 2px;
}

@media (prefers-color-scheme: dark) {
  mark {
    background-color: #854d0e;
    color: #fef08a;
  }
}
```

## Edge Cases

### 1. Empty Search Query
**Scenario:** User clears search
**Handling:**
- Show all places (respecting other filters)
- No "no results" message
- Search icon in neutral state
- Instant transition

### 2. Very Short Query (1 character)
**Scenario:** User types single letter
**Handling:**
- Still perform search (may return many results)
- Show result count
- No minimum query length
- Instant feedback

### 3. Special Characters in Search
**Scenario:** User searches "&" or "()"
**Handling:**
- Escape regex special chars
- Treat as literal characters
- No regex injection
- Safe string comparison

### 4. Search with Unicode/Emoji
**Scenario:** User searches "🍕" or "café"
**Handling:**
- UTF-8 support built-in
- Handles accents, CJK, emoji
- Case-insensitive for Latin chars
- Works transparently

### 5. Very Long Search Query
**Scenario:** User pastes long text
**Handling:**
- No query length limit
- Unlikely to match anything (naturally)
- Performance unaffected (simple string search)
- Truncate display if needed

### 6. Search + All Filters Active
**Scenario:** Many filters + search = 0 results
**Handling:**
- Show "No results" with clear actions
- Suggest removing filters OR search
- Both clear buttons available
- User controls granularity

### 7. Rapid Typing
**Scenario:** User types very fast
**Handling:**
- Optional debouncing (150ms)
- Smooth UI updates
- No flickering
- Latest query sempre wins

### 8. Search While Loading Places
**Scenario:** Search bar used before places loaded
**Handling:**
- Disable search input while loading
- Show skeleton/spinner
- Enable once data available
- Preserve typed query (if any)

### 9. Case Sensitivity
**Scenario:** User searches "THAI" vs "thai"
**Handling:**
- Always case-insensitive by default
- No toggle for case sensitivity in MVP
- Both find same results
- User-friendly behavior

### 10. Search Clears on Navigation
**Scenario:** User searches, clicks away, returns
**Handling:**
- Option A: Preserve search in component state
- Option B: Clear search on unmount
- Recommendation: Preserve in session (better UX)
- URL query param (future enhancement)

## Acceptance Criteria

### Functional Requirements
- [ ] Search filters places in real-time
- [ ] Searches name, address, notes, dish names, dish descriptions
- [ ] Case-insensitive matching
- [ ] Partial match support (substring)
- [ ] Clear button removes search
- [ ] Empty search shows all places
- [ ] Works with active filters (AND logic)
- [ ] No API calls (client-side only)

### UI/UX Requirements
- [ ] Search bar prominent at top of page
- [ ] Search icon visible
- [ ] Clear button appears when query exists
- [ ] Result count displayed
- [ ] Matching text highlighted in results
- [ ] Mobile: input font-size 16px (no zoom)
- [ ] Sticky search bar on mobile scroll
- [ ] Smooth transitions

### Performance Requirements
- [ ] Search updates in < 50ms for 100 places
- [ ] No flickering during typing
- [ ] Smooth scrolling with results
- [ ] Debouncing effective (if used)
- [ ] No memory leaks from highlighting

### Accessibility Requirements
- [ ] Keyboard navigation works
- [ ] Screen reader announces result count
- [ ] Clear button accessible via keyboard
- [ ] Focus visible on input
- [ ] Placeholder text clear
- [ ] ARIA labels on search controls

## Testing Requirements

### Unit Tests

```typescript
// lib/search.test.ts
describe('searchPlaces', () => {
  test('filters by place name', () => {
    const places = [
      { name: 'Thai Express', searchString: 'thai express' },
      { name: 'Italian Bistro', searchString: 'italian bistro' }
    ];
    
    const results = searchPlaces(places as any, 'thai');
    expect(results).toHaveLength(1);
    expect(results[0].name).toBe('Thai Express');
  });

  test('case-insensitive search', () => {
    const places = [
      { name: 'Thai Express', searchString: 'thai express' }
    ];
    
    expect(searchPlaces(places as any, 'THAI')).toHaveLength(1);
    expect(searchPlaces(places as any, 'Thai')).toHaveLength(1);
    expect(searchPlaces(places as any, 'thai')).toHaveLength(1);
  });

  test('partial match works', () => {
    const places = [
      { name: 'Australian Cafe', searchString: 'australian cafe' }
    ];
    
    expect(searchPlaces(places as any, 'aus')).toHaveLength(1);
    expect(searchPlaces(places as any, 'cafe')).toHaveLength(1);
  });

  test('searches dish names', () => {
    const places = [
      { 
        name: 'Thai Express',
        dishes: [{ name: 'Pad Thai' }],
        searchString: 'thai express pad thai'
      }
    ];
    
    const results = searchPlaces(places as any, 'pad');
    expect(results).toHaveLength(1);
  });

  test('empty query returns all places', () => {
    const places = [{ name: 'A' }, { name: 'B' }];
    
    expect(searchPlaces(places as any, '')).toHaveLength(2);
    expect(searchPlaces(places as any, '   ')).toHaveLength(2);
  });
});

describe('highlightMatch', () => {
  test('highlights matching text', () => {
    const result = highlightMatch('Thai Express', 'thai');
    expect(result).toBe('<mark>Thai</mark> Express');
  });

  test('case-insensitive highlighting', () => {
    const result = highlightMatch('Thai Express', 'THAI');
    expect(result).toContain('<mark>');
  });

  test('no highlight when no query', () => {
    const result = highlightMatch('Thai Express', '');
    expect(result).toBe('Thai Express');
  });

  test('escapes regex characters', () => {
    const result = highlightMatch('Cost: $10', '$10');
    expect(result).toContain('<mark>$10</mark>');
  });
});
```

### E2E Tests (Playwright)

```typescript
// tests/11-search-functionality.spec.ts
import { test, expect } from '@playwright/test';
import { authenticate, createPlace } from './helpers';

test.describe('Search Functionality', () => {
  test.beforeEach(async ({ page }) => {
    await authenticate(page);
  });

  test('searches places by name', async ({ page }) => {
    await createPlace(page, { name: 'Thai Express', price_level: 'low' });
    await createPlace(page, { name: 'Italian Bistro', price_level: 'medium' });
    
    await page.fill('input[type="search"]', 'thai');
    
    await expect(page.locator('text=Thai Express')).toBeVisible();
    await expect(page.locator('text=Italian Bistro')).not.toBeVisible();
  });

  test('searches are case-insensitive', async ({ page }) => {
    await createPlace(page, { name: 'Thai Express' });
    
    await page.fill('input[type="search"]', 'THAI');
    await expect(page.locator('text=Thai Express')).toBeVisible();
    
    await page.fill('input[type="search"]', 'Thai');
    await expect(page.locator('text=Thai Express')).toBeVisible();
  });

  test('searches dish names', async ({ page }) => {
    await createPlace(page, {
      name: 'Thai Express',
      dishes: [{ name: 'Pad Thai', tags: [] }]
    });
    
    await page.fill('input[type="search"]', 'pad');
    await expect(page.locator('text=Thai Express')).toBeVisible();
  });

  test('shows result count', async ({ page }) => {
    await createPlace(page, { name: 'Thai 1' });
    await createPlace(page, { name: 'Thai 2' });
    await createPlace(page, { name: 'Italian' });
    
    await page.fill('input[type="search"]', 'thai');
    await expect(page.locator('text=/2 places found/i')).toBeVisible();
  });

  test('clear button removes search', async ({ page }) => {
    await createPlace(page, { name: 'Thai Express' });
    await createPlace(page, { name: 'Italian Bistro' });
    
    await page.fill('input[type="search"]', 'thai');
    await expect(page.locator('text=Italian Bistro')).not.toBeVisible();
    
    await page.click('button[aria-label="Clear search"]');
    
    await expect(page.locator('text=Thai Express')).toBeVisible();
    await expect(page.locator('text=Italian Bistro')).toBeVisible();
  });

  test('combines search with filters', async ({ page }) => {
    await createPlace(page, { name: 'Thai Low', categories: ['Thai'], price: 'low' });
    await createPlace(page, { name: 'Thai High', categories: ['Thai'], price: 'high' });
    await createPlace(page, { name: 'Italian Low', categories: ['Italian'], price: 'low' });
    
    await page.check('input[value="low"]');  // Price filter
    await page.fill('input[type="search"]', 'thai');
    
    await expect(page.locator('text=Thai Low')).toBeVisible();
    await expect(page.locator('text=Thai High')).not.toBeVisible();
    await expect(page.locator('text=Italian Low')).not.toBeVisible();
  });

  test('shows no results message', async ({ page }) => {
    await createPlace(page, { name: 'Thai Express' });
    
    await page.fill('input[type="search"]', 'mexican');
    
    await expect(page.locator('text=No places found')).toBeVisible();
  });

  test('mobile: search bar sticky on scroll', async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 667 });
    
    // Create many places to enable scrolling
    for (let i = 0; i < 20; i++) {
      await createPlace(page, { name: `Place ${i}` });
    }
    
    const searchBar = page.locator('.search-bar');
    const initialPosition = await searchBar.boundingBox();
    
    await page.evaluate(() => window.scrollBy(0, 500));
    
    const scrolledPosition = await searchBar.boundingBox();
    
    // Should stay near top (sticky)
    expect(scrolledPosition?.y).toBeLessThan(100);
  });

  test('mobile: input font size prevents zoom', async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 667 });
    
    const input = page.locator('input[type="search"]');
    const fontSize = await input.evaluate(el => 
      window.getComputedStyle(el).fontSize
    );
    
    expect(parseInt(fontSize)).toBeGreaterThanOrEqual(16);
  });
});
```

## Out of Scope

1. **Advanced Search Syntax** - No Boolean operators (AND/OR/NOT)
2. **Search History** - No saving of past searches
3. **Search Suggestions** - No autocomplete dropdown
4. **Search by Category/Tag** - Use filters instead
5. **Fuzzy Matching** - No spell correction
6. **Saved Searches** - No search favorites
7. **Search Analytics** - No tracking of popular searches
8. **Full-Text Search Ranking** - Simple substring match only

## Success Metrics

### Usage Metrics
- [ ] 60%+ of users use search at least once
- [ ] Average 3-5 searches per session
- [ ] 70%+ of searches return results
- [ ] 40%+ of searches combined with filters

### Performance Metrics
- [ ] Search results update in < 50ms
- [ ] No performance degradation with 100+ places
- [ ] Smooth typing experience (60fps)
- [ ] No memory leaks from DOM manipulation

### User Experience Metrics
- [ ] 80%+ of searches successful (find what they want)
- [ ] < 5% "no results" searches
- [ ] 90%+ understand how to use search
- [ ] Clear button used in 30% of searches

---

**Version:** 1.0
**Last Updated:** February 9, 2026
**Dependencies:** Places (PRP-01), Dishes (PRP-03)
**Related PRPs:** PRP-06 (Filtering System), PRP-12 (Mobile Optimization)
