# PRP-03: Dishes CRUD Operations

## Feature Overview

Dishes represent specific menu items available at each place. Users can add dishes with names, descriptions, and dietary tags to help with filtering and decision-making. This feature is essential for the Random Picker's tag-based filtering and helps groups remember what to order at specific places.

**Key Capabilities:**
- Add dishes to places with name and optional description
- Assign multiple dietary tags per dish (Halal, Vegan, Vegetarian, etc.)
- View all dishes for a place
- Edit dish details and tags
- Delete dishes
- One-to-many relationship (place has many dishes)
- Cascade deletion when place is deleted

## User Stories

### Primary Users
1. **Group Decision Maker** - Needs to know menu options before going
2. **Dietary Tracker** - Wants to remember which dishes meet dietary needs
3. **Favorites Collector** - Catalogs best dishes at each place

### User Stories

**As a group decision maker**, I want to:
- Add dishes I've tried to remember menu options
- See all dishes when picking a place
- Know which dishes have specific tags (halal, vegan)
- Make informed choices for group meals

**As a dietary tracker**, I want to:
- Tag dishes with dietary properties
- Filter places by dishes with specific tags
- Remember safe options at each restaurant
- Share recommendations with dietary restrictions

**As a favorites collector**, I want to:
- List my favorite dishes at each place
- Add descriptions to remember what makes them special
- Quickly recall what to order
- Build a personal food database

## User Flow

### Adding a Dish

```
1. User expands a place card
2. "Dishes" section shows existing dishes
3. User clicks "Add Dish" button
4. Form appears with fields:
   - Name* (required)
   - Description (optional textarea)
   - Tags (multi-select checkboxes)
5. User fills:
   - Name: "Pad Thai"
   - Description: "Spicy with extra peanuts"
   - Checks: "Vegetarian", "Spicy"
6. User clicks "Save"
7. Validation: Name not empty
8. API POST /api/dishes creates dish
9. Dish appears in list immediately
10. Success message shown
11. Form closes/resets
```

### Viewing Dishes

```
1. User expands place card
2. "Dishes" section shows:
   - Dish name (bold)
   - Description (if provided)
   - Tag badges (color-coded)
   - Edit and Delete buttons
3. If no dishes: "No dishes added yet"
4. Dishes sorted alphabetically by name
```

### Editing a Dish

```
1. User clicks "Edit" button on dish
2. Form pre-populated with current values
3. User modifies:
   - Changes name
   - Updates description
   - Adds/removes tags
4. User clicks "Save Changes"
5. API PUT /api/dishes/[id] updates dish
6. Updates appear immediately
7. Success message shown
```

### Deleting a Dish

```
1. User clicks "Delete" button on dish
2. Confirmation dialog: "Delete [Dish Name]?"
3. User confirms
4. API DELETE /api/dishes/[id] removes dish
5. Dish removed from UI immediately
6. Success message shown
```

## Technical Requirements

### Database Schema

```sql
CREATE TABLE IF NOT EXISTS dishes (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  place_id INTEGER NOT NULL,
  name TEXT NOT NULL,
  description TEXT,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL,
  FOREIGN KEY (place_id) REFERENCES places(id) ON DELETE CASCADE
);

-- Many-to-many with tags
CREATE TABLE IF NOT EXISTS dishes_tags (
  dish_id INTEGER NOT NULL,
  tag_id INTEGER NOT NULL,
  PRIMARY KEY (dish_id, tag_id),
  FOREIGN KEY (dish_id) REFERENCES dishes(id) ON DELETE CASCADE,
  FOREIGN KEY (tag_id) REFERENCES tags(id) ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_dishes_place ON dishes(place_id);
CREATE INDEX IF NOT EXISTS idx_dishes_tags_dish ON dishes_tags(dish_id);
CREATE INDEX IF NOT EXISTS idx_dishes_tags_tag ON dishes_tags(tag_id);
```

### TypeScript Types

```typescript
// lib/db.ts
export interface Dish {
  id: number;
  place_id: number;
  name: string;
  description: string | null;
  created_at: string;
  updated_at: string;
}

export interface DishWithTags extends Dish {
  tags: Tag[];
}

export interface CreateDishInput {
  name: string;
  description?: string;
  tag_ids: number[];
}

export interface UpdateDishInput extends Partial<CreateDishInput> {
  id: number;
}
```

### API Endpoints

#### GET /api/dishes?place_id=[id]
**Purpose:** Get all dishes for a place

**Query Parameters:**
- place_id: required

**Response:**
```typescript
{
  dishes: DishWithTags[]  // Sorted alphabetically
}
```

**Status Codes:**
- 200: Success
- 400: Missing place_id
- 401: Not authenticated
- 404: Place not found or doesn't belong to user

#### GET /api/dishes/[id]
**Purpose:** Get single dish details

**Response:**
```typescript
{
  dish: DishWithTags
}
```

**Status Codes:**
- 200: Success
- 401: Not authenticated
- 404: Dish not found or place doesn't belong to user

#### POST /api/dishes
**Purpose:** Create new dish

**Request Body:**
```typescript
{
  place_id: number,         // Required
  name: string,             // Required, 1-100 chars
  description?: string,     // Optional, max 500 chars
  tag_ids: number[]         // Can be empty
}
```

**Response:**
```typescript
{
  dish: DishWithTags
}
```

**Validation:**
- name: trimmed, 1-100 chars
- description: max 500 chars if provided
- tag_ids: must exist and belong to user
- place_id: must exist and belong to user

**Status Codes:**
- 201: Created
- 400: Validation error
- 401: Not authenticated
- 404: Place not found

#### PUT /api/dishes/[id]
**Purpose:** Update dish

**Request Body:**
```typescript
{
  name?: string,
  description?: string,
  tag_ids?: number[]
}
```

**Response:**
```typescript
{
  dish: DishWithTags
}
```

**Status Codes:**
- 200: Updated
- 400: Validation error
- 401: Not authenticated
- 404: Dish not found or place doesn't belong to user

#### DELETE /api/dishes/[id]
**Purpose:** Delete dish

**Response:**
```typescript
{
  message: "Dish deleted successfully"
}
```

**Status Codes:**
- 200: Deleted
- 401: Not authenticated
- 404: Dish not found or place doesn't belong to user

### Database Operations (lib/db.ts)

```typescript
export const dishDB = {
  // Create dish with tags
  create: (userId: number, placeId: number, input: CreateDishInput): DishWithTags => {
    // Verify place belongs to user
    const place = placeDB.getById(userId, placeId);
    if (!place) throw new Error('Place not found');

    const now = getSingaporeNow().toISOString();
    
    const result = db.prepare(`
      INSERT INTO dishes (place_id, name, description, created_at, updated_at)
      VALUES (?, ?, ?, ?, ?)
    `).run(
      placeId,
      input.name.trim(),
      input.description || null,
      now,
      now
    );

    const dishId = result.lastInsertRowid as number;

    // Assign tags
    if (input.tag_ids.length > 0) {
      const stmt = db.prepare('INSERT INTO dishes_tags (dish_id, tag_id) VALUES (?, ?)');
      for (const tagId of input.tag_ids) {
        stmt.run(dishId, tagId);
      }
    }

    return dishDB.getById(dishId)!;
  },

  // Get all dishes for place
  getAllForPlace: (placeId: number): DishWithTags[] => {
    const dishes = db.prepare('SELECT * FROM dishes WHERE place_id = ? ORDER BY name ASC')
      .all(placeId) as Dish[];
    
    return dishes.map(dish => ({
      ...dish,
      tags: dishDB.getTags(dish.id)
    }));
  },

  // Get single dish by ID
  getById: (dishId: number): DishWithTags | null => {
    const dish = db.prepare('SELECT * FROM dishes WHERE id = ?')
      .get(dishId) as Dish | undefined;
    
    if (!dish) return null;
    
    return {
      ...dish,
      tags: dishDB.getTags(dishId)
    };
  },

  // Get tags for dish
  getTags: (dishId: number): Tag[] => {
    return db.prepare(`
      SELECT t.* FROM tags t
      JOIN dishes_tags dt ON t.id = dt.tag_id
      WHERE dt.dish_id = ?
    `).all(dishId) as Tag[];
  },

  // Update dish
  update: (userId: number, dishId: number, input: Partial<CreateDishInput>): DishWithTags | null => {
    const existing = dishDB.getById(dishId);
    if (!existing) return null;

    // Verify place belongs to user
    const place = placeDB.getById(userId, existing.place_id);
    if (!place) return null;

    const now = getSingaporeNow().toISOString();
    
    const updates: string[] = [];
    const values: any[] = [];

    if (input.name !== undefined) {
      updates.push('name = ?');
      values.push(input.name.trim());
    }
    if (input.description !== undefined) {
      updates.push('description = ?');
      values.push(input.description || null);
    }

    updates.push('updated_at = ?');
    values.push(now);
    values.push(dishId);

    db.prepare(`UPDATE dishes SET ${updates.join(', ')} WHERE id = ?`).run(...values);

    // Update tags if provided
    if (input.tag_ids !== undefined) {
      db.prepare('DELETE FROM dishes_tags WHERE dish_id = ?').run(dishId);
      
      if (input.tag_ids.length > 0) {
        const stmt = db.prepare('INSERT INTO dishes_tags (dish_id, tag_id) VALUES (?, ?)');
        for (const tagId of input.tag_ids) {
          stmt.run(dishId, tagId);
        }
      }
    }

    return dishDB.getById(dishId);
  },

  // Delete dish
  delete: (userId: number, dishId: number): boolean => {
    const dish = dishDB.getById(dishId);
    if (!dish) return false;

    // Verify place belongs to user
    const place = placeDB.getById(userId, dish.place_id);
    if (!place) return false;

    const result = db.prepare('DELETE FROM dishes WHERE id = ?').run(dishId);
    return result.changes > 0;
  }
};
```

## UI Components

### Dish List within Place Card

```tsx
function DishList({ placeId, userId }: { placeId: number; userId: number }) {
  const [dishes, setDishes] = useState<DishWithTags[]>([]);
  const [isAdding, setIsAdding] = useState(false);

  useEffect(() => {
    fetchDishes();
  }, [placeId]);

  const fetchDishes = async () => {
    const res = await fetch(`/api/dishes?place_id=${placeId}`);
    const data = await res.json();
    setDishes(data.dishes);
  };

  return (
    <div className="mt-4 border-t pt-4">
      <div className="flex justify-between items-center mb-3">
        <h4 className="font-semibold">Dishes</h4>
        <button
          onClick={() => setIsAdding(true)}
          className="text-sm text-blue-600 hover:text-blue-800"
        >
          + Add Dish
        </button>
      </div>

      {dishes.length === 0 ? (
        <p className="text-sm text-gray-500">No dishes added yet</p>
      ) : (
        <div className="space-y-3">
          {dishes.map(dish => (
            <DishItem
              key={dish.id}
              dish={dish}
              onUpdate={fetchDishes}
              onDelete={fetchDishes}
            />
          ))}
        </div>
      )}

      {isAdding && (
        <DishForm
          placeId={placeId}
          onSuccess={() => {
            setIsAdding(false);
            fetchDishes();
          }}
          onCancel={() => setIsAdding(false)}
        />
      )}
    </div>
  );
}
```

### Dish Item

```tsx
function DishItem({ dish, onUpdate, onDelete }: {
  dish: DishWithTags;
  onUpdate: () => void;
  onDelete: () => void;
}) {
  const [isEditing, setIsEditing] = useState(false);

  const handleDelete = async () => {
    if (!confirm(`Delete ${dish.name}?`)) return;
    
    const res = await fetch(`/api/dishes/${dish.id}`, { method: 'DELETE' });
    if (res.ok) onDelete();
  };

  if (isEditing) {
    return (
      <DishForm
        dish={dish}
        onSuccess={() => {
          setIsEditing(false);
          onUpdate();
        }}
        onCancel={() => setIsEditing(false)}
      />
    );
  }

  return (
    <div className="border rounded p-3">
      <div className="flex justify-between items-start">
        <div className="flex-1">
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
        <div className="flex gap-2 ml-2">
          <button
            onClick={() => setIsEditing(true)}
            className="text-blue-600 hover:text-blue-800 text-sm"
          >
            Edit
          </button>
          <button
            onClick={handleDelete}
            className="text-red-600 hover:text-red-800 text-sm"
          >
            Delete
          </button>
        </div>
      </div>
    </div>
  );
}
```

### Dish Form

```tsx
function DishForm({ placeId, dish, onSuccess, onCancel }: {
  placeId?: number;
  dish?: DishWithTags;
  onSuccess: () => void;
  onCancel: () => void;
}) {
  const [name, setName] = useState(dish?.name || '');
  const [description, setDescription] = useState(dish?.description || '');
  const [selectedTagIds, setSelectedTagIds] = useState<number[]>(
    dish?.tags.map(t => t.id) || []
  );
  const [tags, setTags] = useState<Tag[]>([]);

  useEffect(() => {
    fetchTags();
  }, []);

  const fetchTags = async () => {
    const res = await fetch('/api/tags');
    const data = await res.json();
    setTags(data.tags);
  };

  const handleSubmit = async (e: FormEvent) => {
    e.preventDefault();

    const body = {
      ...(placeId && { place_id: placeId }),
      name,
      description: description || undefined,
      tag_ids: selectedTagIds,
    };

    const url = dish ? `/api/dishes/${dish.id}` : '/api/dishes';
    const method = dish ? 'PUT' : 'POST';

    const res = await fetch(url, {
      method,
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(body),
    });

    if (res.ok) onSuccess();
  };

  return (
    <form onSubmit={handleSubmit} className="border rounded p-4 space-y-3">
      <div>
        <label className="block text-sm font-medium mb-1">
          Dish Name <span className="text-red-500">*</span>
        </label>
        <input
          type="text"
          value={name}
          onChange={(e) => setName(e.target.value)}
          className="w-full border rounded px-3 py-2"
          required
          maxLength={100}
          placeholder="e.g., Pad Thai, Margherita Pizza"
        />
      </div>

      <div>
        <label className="block text-sm font-medium mb-1">Description</label>
        <textarea
          value={description}
          onChange={(e) => setDescription(e.target.value)}
          className="w-full border rounded px-3 py-2"
          rows={2}
          maxLength={500}
          placeholder="Ingredients, preparation notes, etc."
        />
      </div>

      <div>
        <label className="block text-sm font-medium mb-2">Tags</label>
        <div className="space-y-2">
          {tags.map(tag => (
            <label key={tag.id} className="flex items-center gap-2">
              <input
                type="checkbox"
                checked={selectedTagIds.includes(tag.id)}
                onChange={() => {
                  setSelectedTagIds(prev =>
                    prev.includes(tag.id)
                      ? prev.filter(id => id !== tag.id)
                      : [...prev, tag.id]
                  );
                }}
              />
              <span>{tag.name}</span>
            </label>
          ))}
        </div>
      </div>

      <div className="flex gap-2 justify-end">
        <button
          type="button"
          onClick={onCancel}
          className="px-4 py-2 border rounded hover:bg-gray-50"
        >
          Cancel
        </button>
        <button
          type="submit"
          className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
        >
          {dish ? 'Save Changes' : 'Add Dish'}
        </button>
      </div>
    </form>
  );
}
```

## Edge Cases

1. **Empty Dish Name**
   - Input: "   "
   - Handling: Trim and reject, show error

2. **Very Long Description**
   - 1000 characters
   - Handling: Enforce 500 char limit

3. **Tag Doesn't Belong to User**
   - Submitting another user's tag ID
   - Handling: Validate tag ownership, return 400

4. **Place Doesn't Belong to User**
   - Creating dish for another user's place
   - Handling: Verify place ownership, return 404

5. **Deleting Place Cascades to Dishes**
   - Place has 20 dishes
   - Handling: CASCADE DELETE removes all dishes automatically

6. **No Tags Selected**
   - Empty tag_ids array
   - Handling: Allow, dish has no tags

7. **Duplicate Dish Names**
   - Two dishes named "Pad Thai" at same place
   - Handling: Allow, no uniqueness constraint

8. **Editing Deleted Dish**
   - Form open while dish deleted elsewhere
   - Handling: API returns 404, show error

## Acceptance Criteria

- [ ] Dishes can be added to any place owned by user
- [ ] Name required, 1-100 chars, trimmed
- [ ] Description optional, max 500 chars
- [ ] Multiple tags assignable per dish
- [ ] Dishes sorted alphabetically within place
- [ ] created_at and updated_at use Singapore timezone
- [ ] Editing dish preserves place_id
- [ ] Deleting place cascades to all dishes
- [ ] Cannot manipulate dishes at places not owned by user
- [ ] Tag badges show on dish items
- [ ] Empty state shown when no dishes

## Testing Requirements

### E2E Tests (Playwright)

```typescript
test.describe('Dishes CRUD', () => {
  test('adds dish to place', async ({ page }) => {
    await helpers.createPlace(page, { name: 'Test Restaurant' });
    
    await page.click('text=Test Restaurant');
    await page.click('text=Add Dish');
    
    await page.fill('input[name="name"]', 'Pad Thai');
    await page.fill('textarea[name="description"]', 'Spicy with peanuts');
    await page.check('input[type="checkbox"][value="vegetarian"]');
    
    await page.click('button:has-text("Add Dish")');
    
    await expect(page.locator('text=Pad Thai')).toBeVisible();
    await expect(page.locator('text=Spicy with peanuts')).toBeVisible();
    await expect(page.locator('.badge:has-text("Vegetarian")')).toBeVisible();
  });

  test('edits existing dish', async ({ page }) => {
    await helpers.createPlaceWithDish(page, {
      placeName: 'Restaurant',
      dishName: 'Original Dish'
    });
    
    await page.click('button:has-text("Edit")');
    await page.fill('input[name="name"]', 'Updated Dish');
    await page.click('button:has-text("Save Changes")');
    
    await expect(page.locator('text=Updated Dish')).toBeVisible();
    await expect(page.locator('text=Original Dish')).not.toBeVisible();
  });

  test('deletes dish with confirmation', async ({ page }) => {
    await helpers.createPlaceWithDish(page, {
      placeName: 'Restaurant',
      dishName: 'To Delete'
    });
    
    page.on('dialog', dialog => dialog.accept());
    await page.click('button:has-text("Delete")');
    
    await expect(page.locator('text=To Delete')).not.toBeVisible();
  });

  test('cascades delete when place deleted', async ({ page }) => {
    await helpers.createPlaceWithDish(page, {
      placeName: 'To Delete Place',
      dishName: 'Dish'
    });
    
    page.on('dialog', dialog => dialog.accept());
    await page.locator('text=To Delete Place').locator('..').locator('button:has-text("Delete")').click();
    
    // Place and dish both gone
    await expect(page.locator('text=To Delete Place')).not.toBeVisible();
  });
});
```

## Out of Scope

1. **Dish Prices** - Not tracked individually
2. **Dish Photos** - No image storage
3. **Dish Ratings** - No rating system
4. **Dish Ordering** - No custom sort order
5. **Dish Sharing** - Per-user dishes only

## Success Metrics

- [ ] Average 3-5 dishes per place
- [ ] 60%+ of dishes have descriptions
- [ ] 70%+ of dishes have at least one tag
- [ ] Dish CRUD operations < 200ms

---

**Version:** 1.0
**Last Updated:** February 9, 2026
**Dependencies:** Places (PRP-01), Tags (PRP-04)
**Related PRPs:** PRP-05 (Random Picker), PRP-06 (Filtering)
