# PRP-08: Price Levels

## Feature Overview

Price Levels provide a simple three-tier budget classification system (Low/Medium/High) for all eating places. This feature enables users to filter by budget, plan spending, and make cost-conscious meal decisions. Price levels are user-customizable based on individual perception, with visual indicators using 💰 symbols for quick recognition.

**Key Capabilities:**
- Three-level system: Low (💰), Medium (💰💰), High (💰💰💰)
- User-customizable cost thresholds
- Visual 💰 indicators on place cards
- Price-based filtering in random picker
- Budget planning support
- Required field on place creation
- Consistent iconography in dark mode

## User Stories

### Primary Users
1. **Budget-Conscious Student** - Someone eating on limited funds
2. **Group Expense Manager** - Person coordinating cost splits
3. **Value Seeker** - User looking for quality at different price points
4. **Flexible Spender** - Someone filtering by occasion (casual vs special)

### User Stories

**As a budget-conscious student**, I want to:
- Filter for only Low price places
- See price level before clicking
- Save money on daily meals
- Know upfront what I'll spend
- Avoid unexpected expensive bills

**As a group expense manager**, I want to:
- Find places within group budget
- Filter by Low + Medium for mixed budgets
- Show price levels when suggesting places
- Plan total meal costs
- Balance quality and affordability

**As a value seeker**, I want to:
- Explore all price levels for different occasions
- Find hidden gems in Low tier
- Know when to splurge (High price)
- Compare value across price levels
- Make informed budget decisions

**As a flexible spender**, I want to:
- Use High for business dinners
- Use Low for quick lunches
- Switch filters based on occasion
- Tag favorites at each price level
- Plan spending by meal type

## User Flow

### Setting Price Level on New Place

```
1. User clicks "Add New Place"
2. Form displays with required fields:
   - Name (text input)
   - Price Level* (dropdown, required)
3. User clicks Price Level dropdown
4. Options shown with visual indicators:
   - 💰 Low - Budget-friendly
   - 💰💰 Medium - Mid-range
   - 💰💰💰 High - Premium
5. User selects "💰 Low"
6. Example text shows: "Typical: SGD 5-10 per person"
7. User fills other fields
8. Clicks "Save"
9. Validation checks price_level not null
10. Place created with price_level = 'low'
11. Place card shows: 💰 badge prominently
```

### Filtering by Price Level

```
User scenario: "I have SGD 10 budget for lunch"

1. User opens main page
2. All 30 places visible
3. User checks "💰 Low" in Price filter
4. Counter updates: "12 places match"
5. Only Low-priced places shown
6. Each card displays: 💰 badge
7. User also checks "Near" distance
8. Counter: "5 places match" (Low + Near)
9. User clicks "Pick for Me!"
10. Random pick from 5 affordable, nearby places
11. Result card shows: 💰 and distance
```

### Updating Price Level

```
User scenario: "Restaurant increased prices, now mid-range"

1. User views place card for "Thai Express"
2. Currently shows: 💰 (Low)
3. User clicks "Edit"
4. Form pre-populated with price_level = 'low'
5. User changes dropdown to "💰💰 Medium"
6. Explanation updates: "Typical: SGD 10-25 per person"
7. User clicks "Save Changes"
8. Place card updates immediately: 💰💰
9. If user had Low filter active, place disappears from view
10. Place appears when Medium filter checked
```

### Multi-Price Group Decision

```
Group scenario: Mix of budgets

Person A: "I'm okay with anything up to medium"
Person B: "Let's keep it low budget"

1. User checks both:
   - 💰 Low
   - 💰💰 Medium
2. Counter: "18 places match" (Low OR Medium)
3. Combines with other filters:
   - Halal tag
   - Near distance
4. Counter: "6 places"
5. Click "Pick for Me!"
6. Result satisfies everyone's budget
```

### Understanding Price Levels

```
New user: "What does Low mean?"

1. User hovers over 💰 Low badge
2. Tooltip appears:
   "Budget-friendly: ~SGD 5-10
   E.g., food courts, hawker centers"
3. User clicks help icon
4. Price guide modal opens:
   
   LOW (💰):
   - Hawker stalls: $3-5
   - Food courts: $5-8
   - Budget chains: $6-10
   
   MEDIUM (💰💰):
   - Casual dining: $10-15
   - Standard restaurants: $15-25
   - Cafe meals: $12-20
   
   HIGH (💰💰💰):
   - Fine dining: $25-50
   - Premium buffets: $40-80
   - Upscale cafes: $30-40

5. User understands thresholds
6. Assigns price levels consistently
```

## Technical Requirements

### Database Schema

```sql
-- Existing schema, no changes needed
CREATE TABLE IF NOT EXISTS places (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id INTEGER NOT NULL,
  name TEXT NOT NULL,
  address TEXT,
  lat REAL,
  lng REAL,
  price_level TEXT NOT NULL CHECK(price_level IN ('low', 'medium', 'high')),
  notes TEXT,
  google_place_id TEXT,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- price_level is required (NOT NULL)
-- CHECK constraint ensures only valid values
-- Stored as lowercase string for consistency
```

### TypeScript Types

```typescript
// lib/db.ts
export type PriceLevel = 'low' | 'medium' | 'high';

export interface Place {
  id: number;
  user_id: number;
  name: string;
  address: string | null;
  lat: number | null;
  lng: number | null;
  price_level: PriceLevel;  // Required, never null
  notes: string | null;
  google_place_id: string | null;
  created_at: string;
  updated_at: string;
}

export interface PriceLevelInfo {
  value: PriceLevel;
  label: string;
  emoji: string;
  description: string;
  examples: string[];
  typical_cost_sgd: string;
  color: string;
  bgClass: string;
  textClass: string;
}

export const PRICE_LEVELS: Record<PriceLevel, PriceLevelInfo> = {
  low: {
    value: 'low',
    label: 'Low',
    emoji: '💰',
    description: 'Budget-friendly, affordable options',
    examples: ['Hawker centers', 'Food courts', 'Budget chains'],
    typical_cost_sgd: '5-10',
    color: 'green',
    bgClass: 'bg-green-100 dark:bg-green-900/20',
    textClass: 'text-green-800 dark:text-green-200'
  },
  medium: {
    value: 'medium',
    label: 'Medium',
    emoji: '💰💰',
    description: 'Mid-range casual dining',
    examples: ['Casual restaurants', 'Standard chains', 'Cafes'],
    typical_cost_sgd: '10-25',
    color: 'yellow',
    bgClass: 'bg-yellow-100 dark:bg-yellow-900/20',
    textClass: 'text-yellow-800 dark:text-yellow-200'
  },
  high: {
    value: 'high',
    label: 'High',
    emoji: '💰💰💰',
    description: 'Premium and fine dining',
    examples: ['Fine dining', 'Premium buffets', 'Upscale cafes'],
    typical_cost_sgd: '25+',
    color: 'red',
    bgClass: 'bg-red-100 dark:bg-red-900/20',
    textClass: 'text-red-800 dark:text-red-200'
  }
};
```

### API Endpoints

#### GET /api/places
Query parameter `price` filters by one or more price levels.

```typescript
// Query parameters
{
  price?: string  // Comma-separated: 'low', 'medium', 'high'
}

// Example requests:
GET /api/places?price=low
GET /api/places?price=low,medium
GET /api/places?price=high

// Response includes price_level for each place
{
  places: [
    {
      id: 1,
      name: "Hawker Center",
      price_level: "low",
      // ... other fields
    }
  ]
}
```

#### POST /api/places
Create place with required price_level.

```typescript
// Request body
{
  name: string;
  price_level: 'low' | 'medium' | 'high';  // Required
  // ... other optional fields
}

// Validation error if missing:
{
  error: "price_level is required",
  status: 400
}
```

#### PUT /api/places/[id]
Update place including price level.

```typescript
// Request body (partial update)
{
  price_level?: 'low' | 'medium' | 'high';
  // ... other fields
}

// If provided, validates enum value
// If not provided, keeps existing value
```

### Form Validation

```typescript
// Validation schema (Zod example)
import { z } from 'zod';

const PlaceSchema = z.object({
  name: z.string().min(1, 'Name is required').trim(),
  price_level: z.enum(['low', 'medium', 'high'], {
    required_error: 'Price level is required',
    invalid_type_error: 'Invalid price level'
  }),
  address: z.string().optional(),
  lat: z.number().optional(),
  lng: z.number().optional(),
  notes: z.string().optional(),
  category_ids: z.array(z.number()).default([])
});

// Usage in API route
export async function POST(request: NextRequest) {
  const session = await getSession();
  if (!session) return /* auth error */;
  
  const body = await request.json();
  
  try {
    const validatedData = PlaceSchema.parse(body);
    // Create place with validated data
  } catch (error) {
    if (error instanceof z.ZodError) {
      return NextResponse.json(
        { error: error.errors[0].message },
        { status: 400 }
      );
    }
  }
}
```

### Database Operations

```typescript
// lib/db.ts
export const placeDB = {
  create(data: CreatePlaceInput): Place {
    const now = getSingaporeNow().toISOString();
    
    // Validate price_level before insert
    if (!['low', 'medium', 'high'].includes(data.price_level)) {
      throw new Error('Invalid price_level');
    }
    
    const stmt = db.prepare(`
      INSERT INTO places (user_id, name, address, lat, lng, price_level, notes, google_place_id, created_at, updated_at)
      VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
    `);
    
    const result = stmt.run(
      data.user_id,
      data.name,
      data.address || null,
      data.lat || null,
      data.lng || null,
      data.price_level,  // Required, validated above
      data.notes || null,
      data.google_place_id || null,
      now,
      now
    );
    
    // ... rest of implementation
  },
  
  filterByPrice(userId: number, priceLevels: PriceLevel[]): Place[] {
    if (!priceLevels.length) return this.getAll(userId);
    
    const placeholders = priceLevels.map(() => '?').join(',');
    const stmt = db.prepare(`
      SELECT * FROM places
      WHERE user_id = ? AND price_level IN (${placeholders})
      ORDER BY name ASC
    `);
    
    return stmt.all(userId, ...priceLevels) as Place[];
  }
};
```

## UI Components

### Price Level Dropdown

```tsx
// components/PriceLevelSelect.tsx
import { PRICE_LEVELS, PriceLevel } from '@/lib/db';

interface PriceLevelSelectProps {
  value: PriceLevel;
  onChange: (value: PriceLevel) => void;
  required?: boolean;
}

export function PriceLevelSelect({ value, onChange, required = false }: PriceLevelSelectProps) {
  return (
    <div className="form-group">
      <label className="block text-sm font-medium mb-2">
        Price Level
        {required && <span className="text-red-500 ml-1">*</span>}
      </label>
      
      <select
        value={value}
        onChange={(e) => onChange(e.target.value as PriceLevel)}
        required={required}
        className="w-full p-3 border rounded-lg focus:ring-2 focus:ring-blue-500 dark:bg-gray-800 dark:border-gray-700"
      >
        <option value="">Select price level...</option>
        {Object.values(PRICE_LEVELS).map((level) => (
          <option key={level.value} value={level.value}>
            {level.emoji} {level.label} - {level.description}
          </option>
        ))}
      </select>
      
      {value && (
        <p className="text-xs text-gray-600 dark:text-gray-400 mt-2">
          Typical cost: SGD {PRICE_LEVELS[value].typical_cost_sgd} per person
        </p>
      )}
    </div>
  );
}
```

### Price Badge Component

```tsx
// components/PriceBadge.tsx
import { PRICE_LEVELS, PriceLevel } from '@/lib/db';

interface PriceBadgeProps {
  level: PriceLevel;
  showLabel?: boolean;
  size?: 'sm' | 'md' | 'lg';
}

export function PriceBadge({ level, showLabel = false, size = 'md' }: PriceBadgeProps) {
  const info = PRICE_LEVELS[level];
  
  const sizeClasses = {
    sm: 'text-xs px-2 py-1',
    md: 'text-sm px-3 py-1',
    lg: 'text-base px-4 py-2'
  };
  
  return (
    <span 
      className={`inline-flex items-center rounded-full font-medium ${info.bgClass} ${info.textClass} ${sizeClasses[size]}`}
      title={`${info.label}: ${info.description} (SGD ${info.typical_cost_sgd})`}
    >
      <span>{info.emoji}</span>
      {showLabel && (
        <span className="ml-1">{info.label}</span>
      )}
    </span>
  );
}
```

### Price Filter Checkboxes

```tsx
// components/PriceFilter.tsx
import { PRICE_LEVELS, PriceLevel } from '@/lib/db';

interface PriceFilterProps {
  selected: PriceLevel[];
  onChange: (levels: PriceLevel[]) => void;
}

export function PriceFilter({ selected, onChange }: PriceFilterProps) {
  const togglePrice = (level: PriceLevel) => {
    if (selected.includes(level)) {
      onChange(selected.filter(l => l !== level));
    } else {
      onChange([...selected, level]);
    }
  };
  
  return (
    <div className="price-filter">
      <h3 className="font-semibold mb-2 text-lg">Price Level</h3>
      <div className="space-y-2">
        {Object.values(PRICE_LEVELS).map((level) => (
          <label 
            key={level.value}
            className="flex items-center space-x-3 p-3 border rounded cursor-pointer hover:bg-gray-50 dark:hover:bg-gray-700 touch-manipulation"
          >
            <input
              type="checkbox"
              className="w-5 h-5 min-w-[20px] min-h-[20px]"
              checked={selected.includes(level.value)}
              onChange={() => togglePrice(level.value)}
            />
            <span className="text-2xl">{level.emoji}</span>
            <div className="flex-1">
              <div className="font-medium">{level.label}</div>
              <div className="text-xs text-gray-600 dark:text-gray-400">
                SGD {level.typical_cost_sgd}
              </div>
            </div>
          </label>
        ))}
      </div>
    </div>
  );
}
```

### Price Guide Modal

```tsx
// components/PriceGuideModal.tsx
import { PRICE_LEVELS } from '@/lib/db';

interface PriceGuideModalProps {
  isOpen: boolean;
  onClose: () => void;
}

export function PriceGuideModal({ isOpen, onClose }: PriceGuideModalProps) {
  if (!isOpen) return null;
  
  return (
    <div className="fixed inset-0 bg-black/50 flex items-center justify-center p-4 z-50">
      <div className="bg-white dark:bg-gray-800 rounded-lg max-w-2xl w-full max-h-[90vh] overflow-y-auto p-6">
        <div className="flex justify-between items-center mb-4">
          <h2 className="text-2xl font-bold">Price Level Guide</h2>
          <button onClick={onClose} className="text-2xl">&times;</button>
        </div>
        
        <p className="text-gray-600 dark:text-gray-400 mb-6">
          Price levels are flexible - assign based on your budget perception.
        </p>
        
        <div className="space-y-6">
          {Object.values(PRICE_LEVELS).map((level) => (
            <div key={level.value} className="border-l-4 pl-4" style={{ borderColor: `var(--${level.color}-500)` }}>
              <div className="flex items-center space-x-2 mb-2">
                <span className="text-3xl">{level.emoji}</span>
                <h3 className="text-xl font-bold">{level.label}</h3>
              </div>
              
              <p className="text-gray-700 dark:text-gray-300 mb-2">
                {level.description}
              </p>
              
              <div className="text-sm text-gray-600 dark:text-gray-400">
                <strong>Typical cost:</strong> SGD {level.typical_cost_sgd} per person
              </div>
              
              <div className="mt-2">
                <strong className="text-sm">Examples:</strong>
                <ul className="list-disc list-inside text-sm text-gray-600 dark:text-gray-400 mt-1">
                  {level.examples.map((example, idx) => (
                    <li key={idx}>{example}</li>
                  ))}
                </ul>
              </div>
            </div>
          ))}
        </div>
        
        <div className="mt-6 p-4 bg-blue-50 dark:bg-blue-900/20 rounded">
          <p className="text-sm text-gray-700 dark:text-gray-300">
            <strong>Note:</strong> These are guidelines based on Singapore prices. 
            Adjust based on your personal budget and expectations.
          </p>
        </div>
      </div>
    </div>
  );
}
```

### Mobile Optimization

```css
/* Touch-friendly price filter */
.price-filter label {
  min-height: 56px;
  touch-action: manipulation;
}

/* Larger emoji on mobile */
@media (max-width: 480px) {
  .price-filter .text-2xl {
    font-size: 1.75rem;
  }
}

/* Price dropdown full width on mobile */
@media (max-width: 640px) {
  .price-level-select {
    width: 100%;
  }
}

/* Badge sizing */
.price-badge {
  line-height: 1.2;
}

/* Dark mode emoji consistency */
@media (prefers-color-scheme: dark) {
  .price-badge {
    filter: brightness(1.1);
  }
}
```

## Edge Cases

### 1. Missing Price Level on Create
**Scenario:** User submits form without selecting price
**Handling:**
- Form validation catches missing required field
- Error message: "Price level is required"
- Highlight dropdown with red border
- Focus on dropdown
- Prevent form submission

### 2. Invalid Price Level Value
**Scenario:** API receives invalid value (e.g., "super_low")
**Handling:**
- Database CHECK constraint rejects insert
- API validation catches before DB call
- Return 400 error: "Invalid price level. Must be low, medium, or high"
- Log suspicious activity (potential tampering)

### 3. Google Maps API Price Mapping
**Scenario:** Google returns price_level 0-4 (different scale)
**Handling:**
- Map Google's scale to our scale:
  - Google 0-1 → Low
  - Google 2-3 → Medium
  - Google 4 → High
- Allow user to adjust after import
- Show both scales in help text

### 4. Price Level Change with Active Filter
**Scenario:** User edits place while price filter active
**Handling:**
- Update place's price_level
- Re-apply active filters to place list
- Place may disappear from view if no longer matches
- Show toast: "Place updated - no longer matches active filters"
- Offer "Clear Filters" button in toast

### 5. All Three Prices Selected
**Scenario:** User checks all three price levels
**Handling:**
- Functionally equivalent to no filter
- Show all places
- Counter accurate
- Allow this state (user preference)

### 6. No Places at Selected Price
**Scenario:** User filters for High, but all places are Low/Medium
**Handling:**
- Counter shows "0 places match"
- Disable "Pick for Me!" button
- Message: "No places at High price level"
- Suggestion: "Try adding high-end restaurants or checking other price levels"

### 7. Cultural Price Perception Differences
**Scenario:** User considers $15 as "Low" instead of "Medium"
**Handling:**
- Guide emphasizes flexibility
- Help text: "Assign based on YOUR budget"
- No strict enforcement of cost ranges
- User's perception is correct for their context

### 8. Bulk Price Update
**Scenario:** User wants to recategorize 20 places
**Handling:**
- No bulk edit UI in MVP
- User must edit individually
- Future enhancement: bulk edit feature
- Workaround: Export, edit JSON, re-import

### 9. Price Level in Export/Import
**Scenario:** Exporting and re-importing places
**Handling:**
- Export includes price_level as string
- Import validates price_level exists and is valid
- JSON example: `"price_level": "low"`
- Case-insensitive import: "Low" → "low"

### 10. Dark Mode Emoji Rendering
**Scenario:** 💰 emoji looks different in dark mode
**Handling:**
- Emoji render natively (OS-dependent)
- Test on iOS, Android, Windows, macOS
- Fallback: use colored text if emoji problematic
- Ensure sufficient contrast in both modes

## Acceptance Criteria

### Functional Requirements
- [ ] Price level required on place creation
- [ ] Three levels: Low, Medium, High only
- [ ] Validation rejects invalid values
- [ ] Price filter supports multi-select
- [ ] Filter uses OR logic (Low OR Medium)
- [ ] Combined with other filters uses AND logic
- [ ] Price badges display on all place cards
- [ ] Editing price level updates immediately

### UI/UX Requirements
- [ ] Dropdown shows emoji + label + description
- [ ] Selected value shows cost range hint
- [ ] Price badges use consistent emoji (💰)
- [ ] Color-coded badges (green/yellow/red)
- [ ] Mobile: dropdown full width
- [ ] Touch targets ≥ 44px for checkboxes
- [ ] Help icon links to price guide modal
- [ ] Dark mode: emojis render clearly

### Data Integrity Requirements
- [ ] price_level column NOT NULL
- [ ] CHECK constraint enforces enum
- [ ] Database rejects invalid values
- [ ] API validation before DB insert
- [ ] Export includes price_level
- [ ] Import validates price_level

### Performance Requirements
- [ ] Price filter applies instantly
- [ ] No delay in badge rendering
- [ ] Dropdown loads in < 100ms
- [ ] Filter count updates in < 200ms

### Accessibility Requirements
- [ ] Dropdown keyboard navigable
- [ ] Screen reader announces price level
- [ ] Required field marked with asterisk
- [ ] Error messages announced
- [ ] Color contrast meets WCAG AA
- [ ] Emoji has alt text equivalent

## Testing Requirements

### Unit Tests

```typescript
// lib/db.test.ts
describe('Price Level Validation', () => {
  test('accepts valid price levels', () => {
    expect(() => placeDB.create({ price_level: 'low', ... })).not.toThrow();
    expect(() => placeDB.create({ price_level: 'medium', ... })).not.toThrow();
    expect(() => placeDB.create({ price_level: 'high', ... })).not.toThrow();
  });

  test('rejects invalid price levels', () => {
    expect(() => placeDB.create({ price_level: 'super_low', ... })).toThrow();
    expect(() => placeDB.create({ price_level: '', ... })).toThrow();
    expect(() => placeDB.create({ price_level: null, ... })).toThrow();
  });

  test('filters by single price level', () => {
    const places = placeDB.filterByPrice(userId, ['low']);
    places.forEach(place => {
      expect(place.price_level).toBe('low');
    });
  });

  test('filters by multiple price levels', () => {
    const places = placeDB.filterByPrice(userId, ['low', 'medium']);
    places.forEach(place => {
      expect(['low', 'medium']).toContain(place.price_level);
    });
  });
});

describe('PRICE_LEVELS constant', () => {
  test('has all three levels', () => {
    expect(PRICE_LEVELS).toHaveProperty('low');
    expect(PRICE_LEVELS).toHaveProperty('medium');
    expect(PRICE_LEVELS).toHaveProperty('high');
  });

  test('each level has required properties', () => {
    Object.values(PRICE_LEVELS).forEach(level => {
      expect(level).toHaveProperty('value');
      expect(level).toHaveProperty('emoji');
      expect(level).toHaveProperty('description');
      expect(level).toHaveProperty('typical_cost_sgd');
    });
  });
});
```

### E2E Tests (Playwright)

```typescript
// tests/08-price-levels.spec.ts
import { test, expect } from '@playwright/test';
import { authenticate, createPlace } from './helpers';

test.describe('Price Levels', () => {
  test.beforeEach(async ({ page }) => {
    await authenticate(page);
  });

  test('requires price level on place creation', async ({ page }) => {
    await page.click('button:has-text("Add New Place")');
    await page.fill('input[name="name"]', 'Test Place');
    await page.click('button:has-text("Save")');
    
    await expect(page.locator('text=/price level is required/i')).toBeVisible();
  });

  test('creates place with low price level', async ({ page }) => {
    await createPlace(page, { name: 'Budget Place', price_level: 'low' });
    
    await expect(page.locator('text=Budget Place')).toBeVisible();
    await expect(page.locator('text=💰').first()).toBeVisible();
  });

  test('displays correct emoji for each price level', async ({ page }) => {
    await createPlace(page, { name: 'Low Place', price_level: 'low' });
    await createPlace(page, { name: 'Medium Place', price_level: 'medium' });
    await createPlace(page, { name: 'High Place', price_level: 'high' });
    
    const lowCard = page.locator('text=Low Place').locator('..');
    await expect(lowCard.locator('text=💰').first()).toBeVisible();
    
    const mediumCard = page.locator('text=Medium Place').locator('..');
    // Medium should show double emoji (implementation-dependent)
    
    const highCard = page.locator('text=High Place').locator('..');
    // High should show triple emoji (implementation-dependent)
  });

  test('filters by single price level', async ({ page }) => {
    await createPlace(page, { name: 'Low Place', price_level: 'low' });
    await createPlace(page, { name: 'High Place', price_level: 'high' });
    
    await page.check('input[value="low"]');
    
    await expect(page.locator('text=Low Place')).toBeVisible();
    await expect(page.locator('text=High Place')).not.toBeVisible();
  });

  test('filters by multiple price levels with OR logic', async ({ page }) => {
    await createPlace(page, { name: 'Low Place', price_level: 'low' });
    await createPlace(page, { name: 'Medium Place', price_level: 'medium' });
    await createPlace(page, { name: 'High Place', price_level: 'high' });
    
    await page.check('input[value="low"]');
    await page.check('input[value="medium"]');
    
    await expect(page.locator('text=Low Place')).toBeVisible();
    await expect(page.locator('text=Medium Place')).toBeVisible();
    await expect(page.locator('text=High Place')).not.toBeVisible();
  });

  test('updates place price level', async ({ page }) => {
    await createPlace(page, { name: 'Place', price_level: 'low' });
    
    await page.click('button:has-text("Edit")');
    await page.selectOption('select[name="price_level"]', 'high');
    await page.click('button:has-text("Save Changes")');
    
    // Check for triple emoji (high price)
    await expect(page.locator('text=💰💰💰').first()).toBeVisible();
  });

  test('shows price guide modal', async ({ page }) => {
    await page.click('button:has-text("?")'); // or help icon
    
    await expect(page.locator('text=Price Level Guide')).toBeVisible();
    await expect(page.locator('text=Budget-friendly')).toBeVisible();
  });

  test('mobile: price dropdown full width', async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 667 });
    
    await page.click('button:has-text("Add New Place")');
    
    const dropdown = page.locator('select[name="price_level"]');
    const box = await dropdown.boundingBox();
    
    expect(box?.width).toBeGreaterThan(300); // Near full width
  });

  test('mobile: price filter touch targets adequate', async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 667 });
    
    const priceCheckbox = page.locator('input[value="low"]');
    const label = priceCheckbox.locator('..');
    const box = await label.boundingBox();
    
    expect(box?.height).toBeGreaterThanOrEqual(44);
  });
});
```

## Out of Scope

1. **Custom Price Levels** - Only Low/Med/High, no user-defined levels
2. **Price Ranges** - No min/max sliders, only discrete levels
3. **Currency Conversion** - SGD only, no multi-currency
4. **Historical Price Tracking** - No price change history
5. **Average Price Calculation** - No automatic cost averaging
6. **Per-Dish Pricing** - Price at place level only, not per dish
7. **Dynamic Pricing** - No time-based or surge pricing
8. **Price Comparisons** - No side-by-side cost comparison tools

## Success Metrics

### Usage Metrics
- [ ] 95%+ of places have price level assigned
- [ ] Price filter used in 50% of random picks
- [ ] Even distribution across price levels (no extreme skew)
- [ ] 30%+ of users filter by Low price

### Data Quality Metrics
- [ ] 0% of places with null price_level (enforced by DB)
- [ ] < 5% of places with "wrong" price level (user reports)
- [ ] Consistent price assignments within categories

### User Experience Metrics
- [ ] < 2% form submission errors due to missing price
- [ ] 90%+ understand price level meanings
- [ ] Price guide modal opened by 40% of new users
- [ ] < 1% requests for additional price levels

---

**Version:** 1.0
**Last Updated:** February 9, 2026
**Dependencies:** Places (PRP-01)
**Related PRPs:** PRP-05 (Random Picker), PRP-06 (Filtering), PRP-09 (Google Maps), PRP-12 (Mobile Optimization)
