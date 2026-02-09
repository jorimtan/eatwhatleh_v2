# PRP-04: Tags Management

## Feature Overview

Tags are dietary and preference labels that can be assigned to dishes, allowing users to filter places based on specific dietary requirements. Each user maintains their own list of tags with default options (Halal, Vegan, Vegetarian) that can be customized. Tags use a many-to-many relationship with dishes, enabling tag-based filtering in the Random Picker.

**Key Capabilities:**
- View default and custom tags
- Create new custom tags
- Edit tag names
- Delete unused tags
- Assign multiple tags to dishes
- Filter places by dish tags (dish-level filtering)
- Color-coded badges for visual distinction

## User Stories

### Primary Users
1. **Dietary Conscious** - Someone with specific dietary restrictions
2. **Group Coordinator** - Planning meals for diverse dietary needs
3. **Allergy Tracker** - Avoiding specific ingredients

### User Stories

**As a dietary conscious person**, I want to:
- See default tags (Halal, Vegan, Vegetarian)
- Create custom tags (Gluten-free, Dairy-free, Nut-free)
- Tag dishes with dietary properties
- Filter random picker to only show places with appropriate dishes
- Trust that tagged dishes meet my needs

**As a group coordinator**, I want to:
- Tag dishes for multiple dietary needs
- Quickly find places that accommodate everyone
- See which dietary options are available at each place
- Make inclusive meal decisions

**As an allergy tracker**, I want to:
- Create tags for allergens (Nut-free, Shellfish-free)
- Mark safe dishes
- Filter out risky places
- Remember which dishes are safe to order

## User Flow

### Viewing Tags

```
1. Tags visible in three contexts:
   a. When adding/editing dishes (checkboxes)
   b. As badges on dish items
   c. In filter checkboxes on main page
2. Each tag shows with distinct color
3. "Manage Tags" button available
```

### Creating Custom Tag

```
1. User clicks "Manage Tags" button
2. Modal/panel opens showing all tags
3. Input field: "New Tag Name"
4. User types "Gluten-free"
5. User clicks "Add Tag"
6. API POST /api/tags creates tag
7. New tag appears in list with auto-assigned color
8. Tag immediately available in dish forms
9. Success message shown
```

### Editing Tag

```
1. User clicks "Edit" next to tag name
2. Inline input appears with current name
3. User changes "Vegan" to "Vegan/Plant-based"
4. User clicks "Save"
5. API PUT /api/tags/[id] updates name
6. All dish badges update immediately
7. Success message shown
```

### Deleting Tag

```
1. User clicks "Delete" next to tag
2. Confirmation dialog:
   "Delete tag 'Halal'? This will remove it from all dishes but won't delete the dishes."
3. User confirms
4. API DELETE /api/tags/[id] removes tag
5. Tag removed from all dish assignments (cascade)
6. Dish items update (badges removed)
7. Tag removed from filter options
8. Success message shown
```

### Assigning Tags to Dishes

```
1. When creating/editing a dish
2. "Tags" section shows checkboxes for all user tags
3. User checks "Halal" and "Spicy"
4. Multiple selections allowed
5. On save, many-to-many relationships created
6. Dish item shows both tag badges
```

## Technical Requirements

### Database Schema

```sql
CREATE TABLE IF NOT EXISTS tags (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id INTEGER NOT NULL,
  name TEXT NOT NULL,
  created_at TEXT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- Many-to-many junction table
CREATE TABLE IF NOT EXISTS dishes_tags (
  dish_id INTEGER NOT NULL,
  tag_id INTEGER NOT NULL,
  PRIMARY KEY (dish_id, tag_id),
  FOREIGN KEY (dish_id) REFERENCES dishes(id) ON DELETE CASCADE,
  FOREIGN KEY (tag_id) REFERENCES tags(id) ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_tags_user ON tags(user_id);
CREATE INDEX IF NOT EXISTS idx_dishes_tags_dish ON dishes_tags(dish_id);
CREATE INDEX IF NOT EXISTS idx_dishes_tags_tag ON dishes_tags(tag_id);

-- Default tags inserted during user registration
```

### TypeScript Types

```typescript
// lib/db.ts
export interface Tag {
  id: number;
  user_id: number;
  name: string;
  created_at: string;
}

export interface CreateTagInput {
  name: string;
}

export interface UpdateTagInput {
  id: number;
  name: string;
}
```

### API Endpoints

#### GET /api/tags
**Purpose:** Get all tags for authenticated user

**Response:**
```typescript
{
  tags: Tag[]  // Sorted alphabetically
}
```

**Status Codes:**
- 200: Success
- 401: Not authenticated

#### POST /api/tags
**Purpose:** Create new custom tag

**Request Body:**
```typescript
{
  name: string  // Required, 1-30 chars, trimmed
}
```

**Response:**
```typescript
{
  tag: Tag
}
```

**Validation:**
- name: trimmed, 1-30 chars
- name: unique per user (case-insensitive)

**Status Codes:**
- 201: Created
- 400: Validation error (empty, duplicate, too long)
- 401: Not authenticated

#### PUT /api/tags/[id]
**Purpose:** Update tag name

**Request Body:**
```typescript
{
  name: string  // Required, 1-30 chars, trimmed
}
```

**Response:**
```typescript
{
  tag: Tag
}
```

**Status Codes:**
- 200: Updated
- 400: Validation error
- 401: Not authenticated
- 404: Tag not found or doesn't belong to user

#### DELETE /api/tags/[id]
**Purpose:** Delete tag (cascade removes from dishes)

**Response:**
```typescript
{
  message: "Tag deleted successfully"
}
```

**Status Codes:**
- 200: Deleted
- 401: Not authenticated
- 404: Tag not found or doesn't belong to user

### Database Operations (lib/db.ts)

```typescript
export const tagDB = {
  // Get all tags for user
  getAll: (userId: number): Tag[] => {
    return db.prepare('SELECT * FROM tags WHERE user_id = ? ORDER BY name ASC')
      .all(userId) as Tag[];
  },

  // Get tag by ID
  getById: (userId: number, tagId: number): Tag | null => {
    const tag = db.prepare('SELECT * FROM tags WHERE id = ? AND user_id = ?')
      .get(tagId, userId) as Tag | undefined;
    return tag || null;
  },

  // Create tag
  create: (userId: number, input: CreateTagInput): Tag => {
    const name = input.name.trim();
    
    // Check for duplicate (case-insensitive)
    const existing = db.prepare(
      'SELECT id FROM tags WHERE user_id = ? AND LOWER(name) = LOWER(?)'
    ).get(userId, name);
    
    if (existing) {
      throw new Error('Tag name already exists');
    }

    const now = getSingaporeNow().toISOString();
    
    const result = db.prepare(`
      INSERT INTO tags (user_id, name, created_at)
      VALUES (?, ?, ?)
    `).run(userId, name, now);

    return tagDB.getById(userId, result.lastInsertRowid as number)!;
  },

  // Update tag name
  update: (userId: number, tagId: number, input: UpdateTagInput): Tag | null => {
    const existing = tagDB.getById(userId, tagId);
    if (!existing) return null;

    const name = input.name.trim();
    
    // Check for duplicate (excluding self)
    const duplicate = db.prepare(`
      SELECT id FROM tags 
      WHERE user_id = ? AND LOWER(name) = LOWER(?) AND id != ?
    `).get(userId, name, tagId);
    
    if (duplicate) {
      throw new Error('Tag name already exists');
    }

    db.prepare('UPDATE tags SET name = ? WHERE id = ? AND user_id = ?')
      .run(name, tagId, userId);

    return tagDB.getById(userId, tagId);
  },

  // Delete tag
  delete: (userId: number, tagId: number): boolean => {
    const result = db.prepare('DELETE FROM tags WHERE id = ? AND user_id = ?')
      .run(tagId, userId);
    return result.changes > 0;
  },

  // Initialize default tags for new user
  initializeDefaults: (userId: number): void => {
    const defaults = ['Halal', 'Vegan', 'Vegetarian'];
    const now = getSingaporeNow().toISOString();
    
    const stmt = db.prepare(`
      INSERT INTO tags (user_id, name, created_at) VALUES (?, ?, ?)
    `);

    for (const name of defaults) {
      stmt.run(userId, name, now);
    }
  }
};
```

### Color Assignment

Colors assigned by hash of tag name for consistency:

```typescript
// utils/colors.ts
const TAG_COLORS = [
  'bg-green-100 text-green-800',
  'bg-purple-100 text-purple-800',
  'bg-yellow-100 text-yellow-800',
  'bg-pink-100 text-pink-800',
  'bg-indigo-100 text-indigo-800',
  'bg-teal-100 text-teal-800',
  'bg-orange-100 text-orange-800',
  'bg-red-100 text-red-800',
];

export function getTagColor(tagName: string): string {
  let hash = 0;
  for (let i = 0; i < tagName.length; i++) {
    hash = tagName.charCodeAt(i) + ((hash << 5) - hash);
  }
  const index = Math.abs(hash) % TAG_COLORS.length;
  return TAG_COLORS[index];
}
```

## UI Components

### Tag Badge

```tsx
function TagBadge({ tag }: { tag: Tag }) {
  const colorClass = getTagColor(tag.name);
  
  return (
    <span className={`px-2 py-1 rounded-full text-xs font-medium ${colorClass}`}>
      {tag.name}
    </span>
  );
}
```

### Manage Tags Panel

```tsx
function ManageTagsPanel({ onClose }: { onClose: () => void }) {
  const [tags, setTags] = useState<Tag[]>([]);
  const [newName, setNewName] = useState('');
  const [editingId, setEditingId] = useState<number | null>(null);
  const [editName, setEditName] = useState('');

  const handleCreate = async (e: FormEvent) => {
    e.preventDefault();
    const res = await fetch('/api/tags', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name: newName }),
    });
    
    if (res.ok) {
      const { tag } = await res.json();
      setTags([...tags, tag].sort((a, b) => a.name.localeCompare(b.name)));
      setNewName('');
    }
  };

  const handleUpdate = async (id: number) => {
    const res = await fetch(`/api/tags/${id}`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name: editName }),
    });
    
    if (res.ok) {
      const { tag } = await res.json();
      setTags(tags.map(t => t.id === id ? tag : t));
      setEditingId(null);
    }
  };

  const handleDelete = async (id: number) => {
    if (!confirm('Delete this tag? It will be removed from all dishes.')) return;
    
    const res = await fetch(`/api/tags/${id}`, { method: 'DELETE' });
    if (res.ok) {
      setTags(tags.filter(t => t.id !== id));
    }
  };

  return (
    <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50">
      <div className="bg-white rounded-lg max-w-md w-full p-6 max-h-[90vh] overflow-y-auto">
        <h2 className="text-xl font-bold mb-4">Manage Tags</h2>
        
        <form onSubmit={handleCreate} className="mb-6">
          <label className="block text-sm font-medium mb-2">
            Add New Tag
          </label>
          <div className="flex gap-2">
            <input
              type="text"
              value={newName}
              onChange={(e) => setNewName(e.target.value)}
              className="flex-1 border rounded px-3 py-2"
              placeholder="e.g., Gluten-free, Spicy"
              maxLength={30}
              required
            />
            <button
              type="submit"
              className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
            >
              Add
            </button>
          </div>
        </form>

        <div className="space-y-2">
          {tags.map(tag => (
            <div key={tag.id} className="flex items-center gap-2 p-2 border rounded">
              {editingId === tag.id ? (
                <>
                  <input
                    type="text"
                    value={editName}
                    onChange={(e) => setEditName(e.target.value)}
                    className="flex-1 border rounded px-2 py-1"
                    autoFocus
                  />
                  <button
                    onClick={() => handleUpdate(tag.id)}
                    className="text-green-600 hover:text-green-800 text-sm"
                  >
                    Save
                  </button>
                  <button
                    onClick={() => setEditingId(null)}
                    className="text-gray-600 hover:text-gray-800 text-sm"
                  >
                    Cancel
                  </button>
                </>
              ) : (
                <>
                  <TagBadge tag={tag} />
                  <div className="flex-1" />
                  <button
                    onClick={() => {
                      setEditingId(tag.id);
                      setEditName(tag.name);
                    }}
                    className="text-blue-600 hover:text-blue-800 text-sm"
                  >
                    Edit
                  </button>
                  <button
                    onClick={() => handleDelete(tag.id)}
                    className="text-red-600 hover:text-red-800 text-sm"
                  >
                    Delete
                  </button>
                </>
              )}
            </div>
          ))}
        </div>

        <button
          onClick={onClose}
          className="mt-6 w-full px-4 py-2 border rounded hover:bg-gray-50"
        >
          Close
        </button>
      </div>
    </div>
  );
}
```

## Edge Cases

1. **Duplicate Tag Names (Case-Insensitive)**
   - User tries to create "halal" when "Halal" exists
   - Handling: Reject with error "Tag name already exists"

2. **Empty or Whitespace Name**
   - Input: "   "
   - Handling: Trim and reject if empty

3. **Very Long Tag Name**
   - Input: 50 characters
   - Handling: Enforce 30 char limit in form and API

4. **Deleting Tag Assigned to Dishes**
   - Tag assigned to 50 dishes
   - Handling: CASCADE DELETE removes from dishes_tags, dishes remain

5. **Editing Tag to Duplicate Name**
   - Changing "Vegan" to "Halal" when "Halal" exists
   - Handling: Validate uniqueness excluding self

6. **No Tags Selected for Dish**
   - User unchecks all tags
   - Handling: Allow, dish has empty tag array

7. **Deleting All Tags**
   - User deletes all including defaults
   - Handling: Allow, but suggest keeping common ones

8. **Tag Belongs to Another User**
   - API request with another user's tag ID
   - Handling: Check user_id in WHERE clause, return 404

## Acceptance Criteria

### Viewing Tags
- [ ] Default tags (Halal, Vegan, Vegetarian) created on user registration
- [ ] Tags sorted alphabetically
- [ ] Each tag has consistent color based on name hash
- [ ] Tags visible in dish forms and filter options

### Creating Tags
- [ ] User can create custom tag with 1-30 char name
- [ ] Name trimmed before saving
- [ ] Duplicate names rejected (case-insensitive)
- [ ] New tag appears immediately in all UI contexts
- [ ] created_at uses Singapore timezone

### Updating Tags
- [ ] User can edit tag name
- [ ] Duplicate detection excludes self
- [ ] All dish badges update immediately
- [ ] Filter options update immediately

### Deleting Tags
- [ ] Confirmation dialog shown
- [ ] Tag removed from all dish assignments (CASCADE)
- [ ] Dishes remain intact
- [ ] Tag removed from filter options
- [ ] Cannot delete another user's tag

### Tag Assignment
- [ ] Multiple tags can be assigned to one dish
- [ ] Dish can have zero tags
- [ ] Removing tag from dish preserves dish and tag
- [ ] Tag badges show on dish items

## Testing Requirements

### E2E Tests (Playwright)

```typescript
test.describe('Tags Management', () => {
  test('creates custom tag', async ({ page }) => {
    await page.click('text=Manage Tags');
    
    await page.fill('input[placeholder*="Gluten-free"]', 'Gluten-free');
    await page.click('button:has-text("Add")');
    
    await expect(page.locator('text=Gluten-free')).toBeVisible();
  });

  test('prevents duplicate tag names', async ({ page }) => {
    await page.click('text=Manage Tags');
    
    await page.fill('input[placeholder*="Gluten-free"]', 'Halal');
    await page.click('button:has-text("Add")');
    
    await expect(page.locator('text=already exists')).toBeVisible();
  });

  test('assigns multiple tags to dish', async ({ page }) => {
    await helpers.createPlaceWithDish(page, {
      placeName: 'Restaurant',
      dishName: 'Dish',
      tags: ['Halal', 'Vegetarian']
    });
    
    await expect(page.locator('.badge:has-text("Halal")')).toBeVisible();
    await expect(page.locator('.badge:has-text("Vegetarian")')).toBeVisible();
  });

  test('deletes tag with cascade', async ({ page }) => {
    // Create dish with tag
    await helpers.createPlaceWithDish(page, {
      placeName: 'Place',
      dishName: 'Dish',
      tags: ['Vegan']
    });
    
    await page.click('text=Manage Tags');
    await page.locator('button:has-text("Delete")').first().click();
    
    page.on('dialog', dialog => dialog.accept());
    
    // Tag removed from dish
    await expect(page.locator('.badge:has-text("Vegan")')).not.toBeVisible();
    // Dish still exists
    await expect(page.locator('text=Dish')).toBeVisible();
  });

  test('filters places by dish tags', async ({ page }) => {
    // Create place with tagged dish
    await helpers.createPlaceWithDish(page, {
      placeName: 'Halal Restaurant',
      dishName: 'Halal Dish',
      tags: ['Halal']
    });
    
    await helpers.createPlaceWithDish(page, {
      placeName: 'Regular Restaurant',
      dishName: 'Regular Dish',
      tags: []
    });
    
    // Apply tag filter
    await page.check('input[type="checkbox"][value="halal"]');
    
    await expect(page.locator('text=Halal Restaurant')).toBeVisible();
    await expect(page.locator('text=Regular Restaurant')).not.toBeVisible();
  });
});
```

## Out of Scope

1. **Tag Icons** - Only colors, no custom icons
2. **Tag Hierarchies** - No parent/child relationships
3. **Tag Attributes** - No severity levels or extra metadata
4. **Tag Sharing** - Each user has isolated tags
5. **Tag Verification** - No official certification system

## Success Metrics

- [ ] Average 5-7 tags per active user
- [ ] 100% of users keep at least 1 default tag
- [ ] 80%+ of dishes have at least one tag
- [ ] < 2% duplicate submission attempts
- [ ] Tag CRUD operations < 200ms response time
- [ ] Tag-based filtering used in 60%+ of random picks

---

**Version:** 1.0
**Last Updated:** February 9, 2026
**Dependencies:** Authentication (PRP-13), Dishes (PRP-03)
**Related PRPs:** PRP-03 (Dishes), PRP-06 (Filtering), PRP-05 (Random Picker)
