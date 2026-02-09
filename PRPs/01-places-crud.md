# PRP-01: Places CRUD Operations

## Feature Overview

The Places CRUD feature allows users to create, read, update, and delete eating places (restaurants, food courts, cafes, etc.) with comprehensive details including name, address, coordinates, price levels, notes, and category assignments. This is the foundational feature of EatWhatLeh, as all other features depend on having places in the system.

**Key Capabilities:**
- Add new eating places with required and optional fields
- View all places with filtering and sorting
- Edit existing place details
- Delete places (with cascade deletion of associated dishes)
- Multi-category assignment per place
- Singapore timezone for created/updated timestamps

## User Stories

### Primary Users
1. **Foodie Group Member** - Someone who wants to maintain a personal list of eating places for group decisions
2. **Decision Maker** - Person who needs a curated list to make meal choices from
3. **Food Explorer** - Someone discovering and cataloging new eating places

### User Stories

**As a foodie group member**, I want to:
- Add a new place I discovered so I can remember it for future meals
- Include the address so I know where to go
- Add coordinates so the app can calculate distance
- Assign multiple categories (e.g., Thai + Halal)
- Set price level so I can filter by budget later

**As a decision maker**, I want to:
- View all my saved places in one list
- See key details at a glance (categories, price, distance)
- Update place information when details change
- Remove places I no longer want to visit

**As a food explorer**, I want to:
- Quickly add places without too many required fields
- Add notes about recommendations or special features
- Organize places by cuisine types

## User Flow

### Adding a Place

```
1. User clicks "Add New Place" button on main page
2. Form appears with fields:
   - Name* (required)
   - Address
   - Latitude
   - Longitude
   - Price Level* (dropdown: Low/Medium/High)
   - Notes (textarea)
   - Categories (multi-select checkboxes)
3. User fills in details:
   - Types "Som Tam Thai Restaurant"
   - Enters address
   - Selects "Low" price
   - Checks "Thai" and "Vegetarian-Friendly" categories
   - Adds note: "Best papaya salad in town"
4. User clicks "Save"
5. Form validates:
   - Name not empty/whitespace
   - Price level selected
6. API POST /api/places creates place
7. Place appears in list immediately
8. Success message shown
9. Form closes/resets
```

### Viewing Places

```
1. User navigates to main page
2. All user's places displayed as cards
3. Each card shows:
   - Place name (bold, large)
   - Address (if provided)
   - Category badges (color-coded)
   - Price level (💰 symbols)
   - Distance badge (if coordinates + user location)
   - Notes preview (first 100 chars)
   - Edit and Delete buttons
4. Places sorted alphabetically by name
5. Click to expand for full details + dishes
```

### Editing a Place

```
1. User clicks "Edit" button on place card
2. Form pre-populated with current values
3. User modifies fields (e.g., changes price from Low to Medium)
4. User adds/removes categories
5. User clicks "Save Changes"
6. API PUT /api/places/[id] updates place
7. Card updates immediately in UI
8. Success message shown
```

### Deleting a Place

```
1. User clicks "Delete" button on place card
2. Confirmation dialog appears:
   "Delete [Place Name]? This will also delete all associated dishes. This cannot be undone."
3. User confirms
4. API DELETE /api/places/[id] removes place
5. All associated dishes deleted (cascade)
6. Place removed from UI immediately
7. Success message shown
```

## Technical Requirements

### Database Schema

```sql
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

CREATE TABLE IF NOT EXISTS places_categories (
  place_id INTEGER NOT NULL,
  category_id INTEGER NOT NULL,
  PRIMARY KEY (place_id, category_id),
  FOREIGN KEY (place_id) REFERENCES places(id) ON DELETE CASCADE,
  FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_places_user ON places(user_id);
CREATE INDEX IF NOT EXISTS idx_places_categories_place ON places_categories(place_id);
CREATE INDEX IF NOT EXISTS idx_places_categories_category ON places_categories(category_id);
```

### TypeScript Types

```typescript
// lib/db.ts
export interface Place {
  id: number;
  user_id: number;
  name: string;
  address: string | null;
  lat: number | null;
  lng: number | null;
  price_level: 'low' | 'medium' | 'high';
  notes: string | null;
  google_place_id: string | null;
  created_at: string;
  updated_at: string;
}

export interface PlaceWithCategories extends Place {
  categories: Category[];
}

export interface CreatePlaceInput {
  name: string;
  address?: string;
  lat?: number;
  lng?: number;
  price_level: 'low' | 'medium' | 'high';
  notes?: string;
  google_place_id?: string;
  category_ids: number[];
}

export interface UpdatePlaceInput extends Partial<CreatePlaceInput> {
  id: number;
}
```

### API Endpoints

#### GET /api/places
**Purpose:** List all places for authenticated user

**Request:**
```typescript
// Query parameters (optional)
{
  categories?: string[],    // Filter by category IDs
  tags?: string[],          // Filter by dish tags
  distance?: string[],      // 'near', 'medium', 'far'
  price?: string[],         // 'low', 'medium', 'high'
  search?: string          // Search in name, address, notes
}
```

**Response:**
```typescript
{
  places: PlaceWithCategories[]
}
```

**Status Codes:**
- 200: Success
- 401: Not authenticated
- 500: Server error

#### GET /api/places/[id]
**Purpose:** Get single place details

**Response:**
```typescript
{
  place: PlaceWithCategories,
  dishes: Dish[]  // All dishes for this place
}
```

**Status Codes:**
- 200: Success
- 401: Not authenticated
- 404: Place not found or doesn't belong to user
- 500: Server error

#### POST /api/places
**Purpose:** Create new place

**Request Body:**
```typescript
{
  name: string,              // Required, non-empty
  address?: string,
  lat?: number,             // -90 to 90
  lng?: number,             // -180 to 180
  price_level: 'low' | 'medium' | 'high',  // Required
  notes?: string,
  google_place_id?: string,
  category_ids: number[]    // Can be empty array
}
```

**Response:**
```typescript
{
  place: PlaceWithCategories
}
```

**Validation:**
- name: trimmed, min 1 char, max 255 chars
- lat: between -90 and 90 if provided
- lng: between -180 and 180 if provided
- price_level: must be 'low', 'medium', or 'high'
- category_ids: must exist and belong to user

**Status Codes:**
- 201: Created
- 400: Validation error
- 401: Not authenticated
- 500: Server error

#### PUT /api/places/[id]
**Purpose:** Update existing place

**Request Body:** Same as POST, all fields optional except what you want to change

**Response:**
```typescript
{
  place: PlaceWithCategories
}
```

**Status Codes:**
- 200: Updated
- 400: Validation error
- 401: Not authenticated
- 404: Place not found or doesn't belong to user
- 500: Server error

#### DELETE /api/places/[id]
**Purpose:** Delete place and cascade delete all dishes

**Response:**
```typescript
{
  message: "Place deleted successfully"
}
```

**Status Codes:**
- 200: Deleted
- 401: Not authenticated
- 404: Place not found or doesn't belong to user
- 500: Server error

### Database Operations (lib/db.ts)

```typescript
export const placeDB = {
  // Create place and assign categories
  create: (userId: number, input: CreatePlaceInput): PlaceWithCategories => {
    const now = getSingaporeNow().toISOString();
    
    const result = db.prepare(`
      INSERT INTO places (user_id, name, address, lat, lng, price_level, notes, google_place_id, created_at, updated_at)
      VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
    `).run(
      userId,
      input.name.trim(),
      input.address || null,
      input.lat || null,
      input.lng || null,
      input.price_level,
      input.notes || null,
      input.google_place_id || null,
      now,
      now
    );

    const placeId = result.lastInsertRowid as number;

    // Assign categories
    if (input.category_ids.length > 0) {
      const stmt = db.prepare('INSERT INTO places_categories (place_id, category_id) VALUES (?, ?)');
      for (const catId of input.category_ids) {
        stmt.run(placeId, catId);
      }
    }

    return placeDB.getById(userId, placeId)!;
  },

  // Get all places for user with categories
  getAll: (userId: number): PlaceWithCategories[] => {
    const places = db.prepare('SELECT * FROM places WHERE user_id = ? ORDER BY name ASC').all(userId) as Place[];
    
    return places.map(place => ({
      ...place,
      categories: placeDB.getCategories(place.id)
    }));
  },

  // Get single place by ID
  getById: (userId: number, placeId: number): PlaceWithCategories | null => {
    const place = db.prepare('SELECT * FROM places WHERE id = ? AND user_id = ?').get(placeId, userId) as Place | undefined;
    
    if (!place) return null;
    
    return {
      ...place,
      categories: placeDB.getCategories(placeId)
    };
  },

  // Get categories for a place
  getCategories: (placeId: number): Category[] => {
    return db.prepare(`
      SELECT c.* FROM categories c
      JOIN places_categories pc ON c.id = pc.category_id
      WHERE pc.place_id = ?
    `).all(placeId) as Category[];
  },

  // Update place
  update: (userId: number, placeId: number, input: Partial<CreatePlaceInput>): PlaceWithCategories | null => {
    const existing = placeDB.getById(userId, placeId);
    if (!existing) return null;

    const now = getSingaporeNow().toISOString();
    
    const updates: string[] = [];
    const values: any[] = [];

    if (input.name !== undefined) {
      updates.push('name = ?');
      values.push(input.name.trim());
    }
    if (input.address !== undefined) {
      updates.push('address = ?');
      values.push(input.address || null);
    }
    if (input.lat !== undefined) {
      updates.push('lat = ?');
      values.push(input.lat || null);
    }
    if (input.lng !== undefined) {
      updates.push('lng = ?');
      values.push(input.lng || null);
    }
    if (input.price_level !== undefined) {
      updates.push('price_level = ?');
      values.push(input.price_level);
    }
    if (input.notes !== undefined) {
      updates.push('notes = ?');
      values.push(input.notes || null);
    }

    updates.push('updated_at = ?');
    values.push(now);

    values.push(placeId, userId);

    db.prepare(`UPDATE places SET ${updates.join(', ')} WHERE id = ? AND user_id = ?`).run(...values);

    // Update categories if provided
    if (input.category_ids !== undefined) {
      // Remove existing
      db.prepare('DELETE FROM places_categories WHERE place_id = ?').run(placeId);
      
      // Add new
      if (input.category_ids.length > 0) {
        const stmt = db.prepare('INSERT INTO places_categories (place_id, category_id) VALUES (?, ?)');
        for (const catId of input.category_ids) {
          stmt.run(placeId, catId);
        }
      }
    }

    return placeDB.getById(userId, placeId);
  },

  // Delete place (cascades to dishes)
  delete: (userId: number, placeId: number): boolean => {
    const result = db.prepare('DELETE FROM places WHERE id = ? AND user_id = ?').run(placeId, userId);
    return result.changes > 0;
  }
};
```

## UI Components

### Place Card (Collapsed State)

```tsx
<div className="border rounded-lg p-4 hover:shadow-md transition-shadow">
  <div className="flex justify-between items-start">
    <div className="flex-1">
      <h3 className="text-lg font-bold">{place.name}</h3>
      {place.address && (
        <p className="text-sm text-gray-600">{place.address}</p>
      )}
      
      <div className="flex flex-wrap gap-2 mt-2">
        {place.categories.map(cat => (
          <span key={cat.id} className="px-2 py-1 rounded text-xs bg-blue-100 text-blue-800">
            {cat.name}
          </span>
        ))}
      </div>

      <div className="flex gap-4 mt-2 text-sm">
        <span>{getPriceSymbols(place.price_level)}</span>
        {distance && <span className="text-gray-600">{distance}km away</span>}
      </div>

      {place.notes && (
        <p className="text-sm text-gray-700 mt-2 line-clamp-2">{place.notes}</p>
      )}
    </div>

    <div className="flex gap-2">
      <button onClick={handleEdit} className="text-blue-600 hover:text-blue-800">
        Edit
      </button>
      <button onClick={handleDelete} className="text-red-600 hover:text-red-800">
        Delete
      </button>
    </div>
  </div>
</div>
```

### Add/Edit Place Form

```tsx
<form onSubmit={handleSubmit} className="space-y-4">
  <div>
    <label className="block text-sm font-medium mb-1">
      Name <span className="text-red-500">*</span>
    </label>
    <input
      type="text"
      value={name}
      onChange={(e) => setName(e.target.value)}
      className="w-full border rounded px-3 py-2"
      required
      minLength={1}
      maxLength={255}
    />
  </div>

  <div>
    <label className="block text-sm font-medium mb-1">Address</label>
    <input
      type="text"
      value={address}
      onChange={(e) => setAddress(e.target.value)}
      className="w-full border rounded px-3 py-2"
    />
  </div>

  <div className="grid grid-cols-2 gap-4">
    <div>
      <label className="block text-sm font-medium mb-1">Latitude</label>
      <input
        type="number"
        step="any"
        min="-90"
        max="90"
        value={lat}
        onChange={(e) => setLat(e.target.value)}
        className="w-full border rounded px-3 py-2"
      />
    </div>
    <div>
      <label className="block text-sm font-medium mb-1">Longitude</label>
      <input
        type="number"
        step="any"
        min="-180"
        max="180"
        value={lng}
        onChange={(e) => setLng(e.target.value)}
        className="w-full border rounded px-3 py-2"
      />
    </div>
  </div>

  <div>
    <label className="block text-sm font-medium mb-1">
      Price Level <span className="text-red-500">*</span>
    </label>
    <select
      value={priceLevel}
      onChange={(e) => setPriceLevel(e.target.value)}
      className="w-full border rounded px-3 py-2"
      required
    >
      <option value="low">💰 Low (Budget-friendly)</option>
      <option value="medium">💰💰 Medium (Mid-range)</option>
      <option value="high">💰💰💰 High (Premium)</option>
    </select>
  </div>

  <div>
    <label className="block text-sm font-medium mb-1">Notes</label>
    <textarea
      value={notes}
      onChange={(e) => setNotes(e.target.value)}
      className="w-full border rounded px-3 py-2"
      rows={3}
    />
  </div>

  <div>
    <label className="block text-sm font-medium mb-2">Categories</label>
    <div className="space-y-2">
      {categories.map(cat => (
        <label key={cat.id} className="flex items-center gap-2">
          <input
            type="checkbox"
            checked={selectedCategoryIds.includes(cat.id)}
            onChange={() => toggleCategory(cat.id)}
          />
          <span>{cat.name}</span>
        </label>
      ))}
    </div>
  </div>

  <div className="flex gap-2 justify-end">
    <button type="button" onClick={onCancel} className="px-4 py-2 border rounded">
      Cancel
    </button>
    <button type="submit" className="px-4 py-2 bg-blue-600 text-white rounded">
      {isEdit ? 'Save Changes' : 'Add Place'}
    </button>
  </div>
</form>
```

## Edge Cases

### Validation Edge Cases

1. **Empty/Whitespace Name**
   - Input: `"   "` (only spaces)
   - Handling: Trim and reject if empty, show error "Name is required"

2. **Invalid Coordinates**
   - Lat > 90 or < -90
   - Lng > 180 or < -180
   - Handling: Show validation error, prevent submission

3. **Very Long Name**
   - Input: 500 character name
   - Handling: Enforce 255 char limit in form and API

4. **Category Doesn't Belong to User**
   - User submits category_id from another user
   - Handling: Validate category ownership in API, return 400 error

5. **Place Doesn't Belong to User**
   - User tries to edit/delete another user's place
   - Handling: Check user_id in WHERE clause, return 404

### Concurrent Operations

6. **Double Submit**
   - User clicks "Save" twice quickly
   - Handling: Disable button after first click, re-enable on response

7. **Editing Deleted Place**
   - User A deletes place while User B has edit form open
   - Handling: API returns 404, show friendly error

### Data Integrity

8. **Deleting Place with Dishes**
   - Place has 50 dishes
   - Handling: Cascade delete all dishes, show count in confirmation

9. **Missing Categories**
   - User deletes a category, place still references it
   - Handling: CASCADE DELETE removes from places_categories

10. **Null vs Empty String**
    - Address field: `null` vs `""`
    - Handling: Treat empty strings as null, normalize in API

### Display Issues

11. **Very Long Address**
    - 500 character address
    - Handling: Use `line-clamp-2` CSS, show full in expanded view

12. **No Categories Assigned**
    - Place has empty category array
    - Handling: Show "No categories" or hide section entirely

13. **Missing Distance Data**
    - Place has no lat/lng, or user denied location
    - Handling: Don't show distance badge

## Acceptance Criteria

### Creating Places
- [ ] User can create place with only name and price level
- [ ] Name is trimmed and validated (non-empty)
- [ ] Price level must be low/medium/high
- [ ] Coordinates validated if provided (-90 to 90 lat, -180 to 180 lng)
- [ ] Multiple categories can be assigned
- [ ] Created place appears immediately in list
- [ ] created_at and updated_at use Singapore timezone
- [ ] Place is associated with authenticated user

### Reading Places
- [ ] User sees only their own places
- [ ] Places sorted alphabetically by name
- [ ] Each place shows: name, address, categories, price, distance (if available)
- [ ] Clicking place expands to show full details and dishes
- [ ] Empty state shown if no places exist

### Updating Places
- [ ] User can modify any field
- [ ] Validation same as create
- [ ] updated_at timestamp updates to Singapore time
- [ ] Categories can be added/removed
- [ ] Changes reflect immediately in UI
- [ ] Cannot update another user's place

### Deleting Places
- [ ] Confirmation dialog shown with place name
- [ ] Warning about deleting dishes included
- [ ] All associated dishes deleted (cascade)
- [ ] Place removed from UI immediately
- [ ] Cannot delete another user's place
- [ ] Associated data in places_categories deleted

## Testing Requirements

### Unit Tests (lib/db.ts)

```typescript
describe('placeDB', () => {
  describe('create', () => {
    it('creates place with required fields only', () => {
      const place = placeDB.create(userId, {
        name: 'Test Restaurant',
        price_level: 'low',
        category_ids: []
      });
      
      expect(place.name).toBe('Test Restaurant');
      expect(place.price_level).toBe('low');
      expect(place.address).toBeNull();
    });

    it('trims whitespace from name', () => {
      const place = placeDB.create(userId, {
        name: '  Som Tam  ',
        price_level: 'medium',
        category_ids: []
      });
      
      expect(place.name).toBe('Som Tam');
    });

    it('assigns multiple categories', () => {
      const place = placeDB.create(userId, {
        name: 'Fusion Restaurant',
        price_level: 'high',
        category_ids: [thaiCatId, italianCatId]
      });
      
      expect(place.categories).toHaveLength(2);
    });
  });

  describe('update', () => {
    it('updates only specified fields', () => {
      const original = placeDB.create(userId, {
        name: 'Original',
        price_level: 'low',
        address: '123 Street',
        category_ids: []
      });

      const updated = placeDB.update(userId, original.id, {
        name: 'Updated'
      });

      expect(updated!.name).toBe('Updated');
      expect(updated!.address).toBe('123 Street'); // Unchanged
    });

    it('returns null for non-existent place', () => {
      const result = placeDB.update(userId, 99999, { name: 'Test' });
      expect(result).toBeNull();
    });
  });

  describe('delete', () => {
    it('deletes place and returns true', () => {
      const place = placeDB.create(userId, {
        name: 'To Delete',
        price_level: 'low',
        category_ids: []
      });

      const result = placeDB.delete(userId, place.id);
      expect(result).toBe(true);
      
      const fetched = placeDB.getById(userId, place.id);
      expect(fetched).toBeNull();
    });

    it('cascades to dishes', () => {
      // Create place with dishes
      const place = placeDB.create(userId, { name: 'Place', price_level: 'low', category_ids: [] });
      dishDB.create(userId, place.id, { name: 'Dish 1', tag_ids: [] });
      
      placeDB.delete(userId, place.id);
      
      const dishes = dishDB.getAllForPlace(place.id);
      expect(dishes).toHaveLength(0);
    });
  });
});
```

### E2E Tests (Playwright)

```typescript
// tests/places-crud.spec.ts
test.describe('Places CRUD', () => {
  test.beforeEach(async ({ page }) => {
    // Login with test user
    await loginAsTestUser(page);
  });

  test('creates a new place with minimum fields', async ({ page }) => {
    await page.click('text=Add New Place');
    
    await page.fill('input[name="name"]', 'Test Restaurant');
    await page.selectOption('select[name="price_level"]', 'low');
    
    await page.click('button:has-text("Add Place")');
    
    await expect(page.locator('text=Test Restaurant')).toBeVisible();
    await expect(page.locator('text=💰')).toBeVisible();
  });

  test('creates place with all fields', async ({ page }) => {
    await page.click('text=Add New Place');
    
    await page.fill('input[name="name"]', 'Som Tam Thai');
    await page.fill('input[name="address"]', '123 Thai Street');
    await page.fill('input[name="lat"]', '1.3521');
    await page.fill('input[name="lng"]', '103.8198');
    await page.selectOption('select[name="price_level"]', 'medium');
    await page.fill('textarea[name="notes"]', 'Best papaya salad');
    await page.check('input[type="checkbox"][value="thai"]');
    
    await page.click('button:has-text("Add Place")');
    
    await expect(page.locator('text=Som Tam Thai')).toBeVisible();
    await expect(page.locator('text=123 Thai Street')).toBeVisible();
    await expect(page.locator('.badge:has-text("Thai")')).toBeVisible();
  });

  test('validates required fields', async ({ page }) => {
    await page.click('text=Add New Place');
    await page.click('button:has-text("Add Place")');
    
    // HTML5 validation should prevent submission
    const nameInput = page.locator('input[name="name"]');
    await expect(nameInput).toHaveAttribute('required', '');
  });

  test('updates existing place', async ({ page }) => {
    // Create place first
    await helpers.createPlace(page, { name: 'Original Name', price_level: 'low' });
    
    await page.click('button:has-text("Edit")');
    await page.fill('input[name="name"]', 'Updated Name');
    await page.selectOption('select[name="price_level"]', 'high');
    await page.click('button:has-text("Save Changes")');
    
    await expect(page.locator('text=Updated Name')).toBeVisible();
    await expect(page.locator('text=💰💰💰')).toBeVisible();
  });

  test('deletes place with confirmation', async ({ page }) => {
    await helpers.createPlace(page, { name: 'To Delete', price_level: 'low' });
    
    await page.click('button:has-text("Delete")');
    
    page.on('dialog', dialog => dialog.accept());
    
    await expect(page.locator('text=To Delete')).not.toBeVisible();
  });

  test('shows distance when coordinates provided', async ({ page, context }) => {
    // Grant geolocation permission
    await context.grantPermissions(['geolocation']);
    await context.setGeolocation({ latitude: 1.3521, longitude: 103.8198 });
    
    await helpers.createPlace(page, {
      name: 'Nearby Place',
      lat: 1.3525,
      lng: 103.8200,
      price_level: 'low'
    });
    
    await expect(page.locator('text=/\\d+\\.\\d+km away/')).toBeVisible();
  });

  test('mobile: touch targets are adequate size', async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 667 }); // iPhone SE
    
    await helpers.createPlace(page, { name: 'Test Place', price_level: 'low' });
    
    const editButton = page.locator('button:has-text("Edit")');
    const box = await editButton.boundingBox();
    
    expect(box?.width).toBeGreaterThanOrEqual(44);
    expect(box?.height).toBeGreaterThanOrEqual(44);
  });
});
```

## Out of Scope

The following are explicitly NOT part of this PRP:

1. **Dishes Management** - Covered in PRP-03
2. **Random Picker Logic** - Covered in PRP-05
3. **Filtering Algorithm** - Covered in PRP-06
4. **Distance Calculation Formula** - Covered in PRP-07
5. **Google Maps Integration** - Covered in PRP-09
6. **Export/Import** - Covered in PRP-10
7. **Search Functionality** - Covered in PRP-11
8. **Authentication** - Covered in PRP-13

## Success Metrics

### Functional Metrics
- [ ] Users can create places in < 30 seconds
- [ ] Place creation success rate > 95%
- [ ] Average places per user > 5 after 1 week
- [ ] Zero data loss incidents on place deletion

### Performance Metrics
- [ ] GET /api/places responds in < 200ms
- [ ] POST /api/places responds in < 300ms
- [ ] UI updates feel instant (< 100ms perceived delay)

### User Experience Metrics
- [ ] < 5% of users need to retry place creation
- [ ] Edit form pre-population works 100% of time
- [ ] Mobile users can tap buttons without zoom (44px+ targets)

### Data Quality Metrics
- [ ] > 70% of places have addresses
- [ ] > 50% of places have coordinates
- [ ] > 80% of places have at least one category
- [ ] Average 2-3 categories per place

---

**Version:** 1.0
**Last Updated:** February 9, 2026
**Dependencies:** Authentication (PRP-13), Categories (PRP-02)
**Related PRPs:** PRP-02 (Categories), PRP-03 (Dishes), PRP-05 (Random Picker)
