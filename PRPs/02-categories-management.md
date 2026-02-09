# PRP-02: Categories Management

## Feature Overview

Categories allow users to organize their eating places by cuisine type or any custom classification scheme. Each user maintains their own list of categories with default options (Thai, Italian, Korean, Japanese) that can be customized. Categories use a many-to-many relationship with places, allowing each place to have multiple categories and each category to be assigned to multiple places.

**Key Capabilities:**
- View default and custom categories
- Create new custom categories
- Edit category names
- Delete unused categories
- Assign multiple categories to places
- Filter places by categories
- Color-coded badges for visual distinction

## User Stories

### Primary Users
1. **Foodie Organizer** - Someone who wants to categorize places by cuisine type
2. **Dietary Planner** - Person organizing by meal types or dietary preferences
3. **Location Organizer** - User categorizing by geographic areas

### User Stories

**As a foodie organizer**, I want to:
- See default categories (Thai, Italian, Korean, Japanese)
- Create custom categories (Chinese, Indian, Western, Malay)
- Assign multiple categories to one place (e.g., Thai + Halal)
- Filter my random picker by cuisine preferences

**As a dietary planner**, I want to:
- Create categories like "Breakfast", "Lunch", "Dinner"
- Organize places by meal type
- Quickly find breakfast spots vs dinner options

**As a location organizer**, I want to:
- Create categories like "Downtown", "Airport", "Suburb"
- Find places near specific areas
- Mix location and cuisine categories

## User Flow

### Viewing Categories

```
1. User navigates to main page
2. Categories visible in two contexts:
   a. As badges on place cards
   b. In filter checkboxes
3. Each category shows with distinct color
4. "Manage Categories" button available
```

### Creating Custom Category

```
1. User clicks "Manage Categories" button
2. Modal/panel opens showing all categories
3. Input field at top: "New Category Name"
4. User types "Chinese"
5. User clicks "Add Category"
6. API POST /api/categories creates category
7. New category appears in list with auto-assigned color
8. Category immediately available in place forms
9. Success message shown
```

### Editing Category

```
1. User clicks "Edit" next to category name
2. Inline input appears with current name
3. User changes "Italian" to "Italian/Pizza"
4. User clicks "Save" or presses Enter
5. API PUT /api/categories/[id] updates name
6. All place cards update badges immediately
7. Success message shown
```

### Deleting Category

```
1. User clicks "Delete" next to category
2. Confirmation dialog shows:
   "Delete category 'Japanese'? This will remove it from all places but won't delete the places."
3. User confirms
4. API DELETE /api/categories/[id] removes category
5. Category removed from all place assignments (cascade)
6. Place cards update (badges removed)
7. Category removed from filter options
8. Success message shown
```

### Assigning Categories to Places

```
1. When creating/editing a place
2. "Categories" section shows checkboxes for all user categories
3. User checks "Thai" and "Vegetarian-Friendly"
4. Multiple selections allowed
5. On save, many-to-many relationships created
6. Place card shows both category badges
```

## Technical Requirements

### Database Schema

```sql
CREATE TABLE IF NOT EXISTS categories (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  user_id INTEGER NOT NULL,
  name TEXT NOT NULL,
  created_at TEXT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- Many-to-many junction table
CREATE TABLE IF NOT EXISTS places_categories (
  place_id INTEGER NOT NULL,
  category_id INTEGER NOT NULL,
  PRIMARY KEY (place_id, category_id),
  FOREIGN KEY (place_id) REFERENCES places(id) ON DELETE CASCADE,
  FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_categories_user ON categories(user_id);
CREATE INDEX IF NOT EXISTS idx_places_categories_place ON places_categories(place_id);
CREATE INDEX IF NOT EXISTS idx_places_categories_category ON places_categories(category_id);

-- Insert default categories for new users
-- (Done in user registration)
```

### TypeScript Types

```typescript
// lib/db.ts
export interface Category {
  id: number;
  user_id: number;
  name: string;
  created_at: string;
}

export interface CreateCategoryInput {
  name: string;
}

export interface UpdateCategoryInput {
  id: number;
  name: string;
}
```

### API Endpoints

#### GET /api/categories
**Purpose:** Get all categories for authenticated user

**Response:**
```typescript
{
  categories: Category[]  // Sorted alphabetically
}
```

**Status Codes:**
- 200: Success
- 401: Not authenticated

#### POST /api/categories
**Purpose:** Create new custom category

**Request Body:**
```typescript
{
  name: string  // Required, 1-50 chars, trimmed
}
```

**Response:**
```typescript
{
  category: Category
}
```

**Validation:**
- name: trimmed, 1-50 chars
- name: unique per user (case-insensitive)

**Status Codes:**
- 201: Created
- 400: Validation error (empty, duplicate, too long)
- 401: Not authenticated

#### PUT /api/categories/[id]
**Purpose:** Update category name

**Request Body:**
```typescript
{
  name: string  // Required, 1-50 chars, trimmed
}
```

**Response:**
```typescript
{
  category: Category
}
```

**Status Codes:**
- 200: Updated
- 400: Validation error
- 401: Not authenticated
- 404: Category not found or doesn't belong to user

#### DELETE /api/categories/[id]
**Purpose:** Delete category (cascade removes from places)

**Response:**
```typescript
{
  message: "Category deleted successfully"
}
```

**Status Codes:**
- 200: Deleted
- 401: Not authenticated
- 404: Category not found or doesn't belong to user

### Database Operations (lib/db.ts)

```typescript
export const categoryDB = {
  // Get all categories for user
  getAll: (userId: number): Category[] => {
    return db.prepare('SELECT * FROM categories WHERE user_id = ? ORDER BY name ASC')
      .all(userId) as Category[];
  },

  // Get category by ID
  getById: (userId: number, categoryId: number): Category | null => {
    const cat = db.prepare('SELECT * FROM categories WHERE id = ? AND user_id = ?')
      .get(categoryId, userId) as Category | undefined;
    return cat || null;
  },

  // Create category
  create: (userId: number, input: CreateCategoryInput): Category => {
    const name = input.name.trim();
    
    // Check for duplicate (case-insensitive)
    const existing = db.prepare(
      'SELECT id FROM categories WHERE user_id = ? AND LOWER(name) = LOWER(?)'
    ).get(userId, name);
    
    if (existing) {
      throw new Error('Category name already exists');
    }

    const now = getSingaporeNow().toISOString();
    
    const result = db.prepare(`
      INSERT INTO categories (user_id, name, created_at)
      VALUES (?, ?, ?)
    `).run(userId, name, now);

    return categoryDB.getById(userId, result.lastInsertRowid as number)!;
  },

  // Update category name
  update: (userId: number, categoryId: number, input: UpdateCategoryInput): Category | null => {
    const existing = categoryDB.getById(userId, categoryId);
    if (!existing) return null;

    const name = input.name.trim();
    
    // Check for duplicate (excluding self)
    const duplicate = db.prepare(`
      SELECT id FROM categories 
      WHERE user_id = ? AND LOWER(name) = LOWER(?) AND id != ?
    `).get(userId, name, categoryId);
    
    if (duplicate) {
      throw new Error('Category name already exists');
    }

    db.prepare('UPDATE categories SET name = ? WHERE id = ? AND user_id = ?')
      .run(name, categoryId, userId);

    return categoryDB.getById(userId, categoryId);
  },

  // Delete category
  delete: (userId: number, categoryId: number): boolean => {
    const result = db.prepare('DELETE FROM categories WHERE id = ? AND user_id = ?')
      .run(categoryId, userId);
    return result.changes > 0;
  },

  // Initialize default categories for new user
  initializeDefaults: (userId: number): void => {
    const defaults = ['Thai', 'Italian', 'Korean', 'Japanese'];
    const now = getSingaporeNow().toISOString();
    
    const stmt = db.prepare(`
      INSERT INTO categories (user_id, name, created_at) VALUES (?, ?, ?)
    `);

    for (const name of defaults) {
      stmt.run(userId, name, now);
    }
  }
};
```

### Color Assignment

Colors assigned by hash of category name for consistency:

```typescript
// utils/colors.ts
const CATEGORY_COLORS = [
  'bg-blue-100 text-blue-800',
  'bg-green-100 text-green-800',
  'bg-yellow-100 text-yellow-800',
  'bg-red-100 text-red-800',
  'bg-purple-100 text-purple-800',
  'bg-pink-100 text-pink-800',
  'bg-indigo-100 text-indigo-800',
  'bg-orange-100 text-orange-800',
];

export function getCategoryColor(categoryName: string): string {
  let hash = 0;
  for (let i = 0; i < categoryName.length; i++) {
    hash = categoryName.charCodeAt(i) + ((hash << 5) - hash);
  }
  const index = Math.abs(hash) % CATEGORY_COLORS.length;
  return CATEGORY_COLORS[index];
}
```

## UI Components

### Category Badge

```tsx
function CategoryBadge({ category }: { category: Category }) {
  const colorClass = getCategoryColor(category.name);
  
  return (
    <span className={`px-2 py-1 rounded text-xs font-medium ${colorClass}`}>
      {category.name}
    </span>
  );
}
```

### Manage Categories Panel

```tsx
function ManageCategoriesPanel({ onClose }: { onClose: () => void }) {
  const [categories, setCategories] = useState<Category[]>([]);
  const [newName, setNewName] = useState('');
  const [editingId, setEditingId] = useState<number | null>(null);
  const [editName, setEditName] = useState('');

  const handleCreate = async (e: FormEvent) => {
    e.preventDefault();
    const res = await fetch('/api/categories', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name: newName }),
    });
    
    if (res.ok) {
      const { category } = await res.json();
      setCategories([...categories, category].sort((a, b) => a.name.localeCompare(b.name)));
      setNewName('');
    }
  };

  const handleUpdate = async (id: number) => {
    const res = await fetch(`/api/categories/${id}`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name: editName }),
    });
    
    if (res.ok) {
      const { category } = await res.json();
      setCategories(categories.map(c => c.id === id ? category : c));
      setEditingId(null);
    }
  };

  const handleDelete = async (id: number) => {
    if (!confirm('Delete this category? It will be removed from all places.')) return;
    
    const res = await fetch(`/api/categories/${id}`, { method: 'DELETE' });
    if (res.ok) {
      setCategories(categories.filter(c => c.id !== id));
    }
  };

  return (
    <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4">
      <div className="bg-white rounded-lg max-w-md w-full p-6">
        <h2 className="text-xl font-bold mb-4">Manage Categories</h2>
        
        <form onSubmit={handleCreate} className="mb-6">
          <label className="block text-sm font-medium mb-2">
            Add New Category
          </label>
          <div className="flex gap-2">
            <input
              type="text"
              value={newName}
              onChange={(e) => setNewName(e.target.value)}
              className="flex-1 border rounded px-3 py-2"
              placeholder="e.g., Chinese, Indian"
              maxLength={50}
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

        <div className="space-y-2 max-h-96 overflow-y-auto">
          {categories.map(category => (
            <div key={category.id} className="flex items-center gap-2 p-2 border rounded">
              {editingId === category.id ? (
                <>
                  <input
                    type="text"
                    value={editName}
                    onChange={(e) => setEditName(e.target.value)}
                    className="flex-1 border rounded px-2 py-1"
                    autoFocus
                  />
                  <button
                    onClick={() => handleUpdate(category.id)}
                    className="text-green-600 hover:text-green-800"
                  >
                    Save
                  </button>
                  <button
                    onClick={() => setEditingId(null)}
                    className="text-gray-600 hover:text-gray-800"
                  >
                    Cancel
                  </button>
                </>
              ) : (
                <>
                  <CategoryBadge category={category} />
                  <div className="flex-1" />
                  <button
                    onClick={() => {
                      setEditingId(category.id);
                      setEditName(category.name);
                    }}
                    className="text-blue-600 hover:text-blue-800 text-sm"
                  >
                    Edit
                  </button>
                  <button
                    onClick={() => handleDelete(category.id)}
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

1. **Duplicate Category Names (Case-Insensitive)**
   - User tries to create "thai" when "Thai" exists
   - Handling: Reject with error "Category name already exists"

2. **Empty or Whitespace Name**
   - Input: "   "
   - Handling: Trim and reject if empty

3. **Very Long Category Name**
   - Input: 100 characters
   - Handling: Enforce 50 char limit in form and API

4. **Deleting Category Assigned to Places**
   - Category assigned to 20 places
   - Handling: CASCADE DELETE removes from places_categories, places remain

5. **Editing Category to Duplicate Name**
   - Changing "Italian" to "Thai" when "Thai" exists
   - Handling: Validate uniqueness excluding self

6. **No Categories Selected for Place**
   - User unchecks all categories
   - Handling: Allow, place has empty category array

7. **Deleting All Categories**
   - User deletes all including defaults
   - Handling: Allow, but suggest keeping at least one

8. **Category Belongs to Another User**
   - API request with another user's category ID
   - Handling: Check user_id in WHERE clause, return 404

## Acceptance Criteria

### Viewing Categories
- [ ] Default categories (Thai, Italian, Korean, Japanese) created on user registration
- [ ] Categories sorted alphabetically
- [ ] Each category has consistent color based on name hash
- [ ] Categories visible in place forms and filter options

### Creating Categories
- [ ] User can create custom category with 1-50 char name
- [ ] Name trimmed before saving
- [ ] Duplicate names rejected (case-insensitive)
- [ ] New category appears immediately in all UI contexts
- [ ] created_at uses Singapore timezone

### Updating Categories
- [ ] User can edit category name
- [ ] Duplicate detection excludes self
- [ ] All place badges update immediately
- [ ] Filter options update immediately

### Deleting Categories
- [ ] Confirmation dialog shown
- [ ] Category removed from all place assignments (CASCADE)
- [ ] Places remain intact
- [ ] Category removed from filter options
- [ ] Cannot delete another user's category

### Category Assignment
- [ ] Multiple categories can be assigned to one place
- [ ] Place can have zero categories
- [ ] Removing category from place preserves place and category
- [ ] Category badges show on place cards

## Testing Requirements

### E2E Tests (Playwright)

```typescript
test.describe('Categories Management', () => {
  test('creates custom category', async ({ page }) => {
    await page.click('text=Manage Categories');
    
    await page.fill('input[placeholder*="Chinese"]', 'Chinese');
    await page.click('button:has-text("Add")');
    
    await expect(page.locator('text=Chinese')).toBeVisible();
  });

  test('prevents duplicate category names', async ({ page }) => {
    await page.click('text=Manage Categories');
    
    await page.fill('input[placeholder*="Chinese"]', 'Thai');
    await page.click('button:has-text("Add")');
    
    await expect(page.locator('text=already exists')).toBeVisible();
  });

  test('assigns multiple categories to place', async ({ page }) => {
    await helpers.createPlace(page, {
      name: 'Fusion Restaurant',
      categories: ['Thai', 'Italian']
    });
    
    await expect(page.locator('.badge:has-text("Thai")')).toBeVisible();
    await expect(page.locator('.badge:has-text("Italian")')).toBeVisible();
  });

  test('deletes category with cascade', async ({ page }) => {
    // Create place with category
    await helpers.createPlace(page, { name: 'Test', categories: ['Thai'] });
    
    await page.click('text=Manage Categories');
    await page.locator('button:has-text("Delete")').first().click();
    
    page.on('dialog', dialog => dialog.accept());
    
    // Category removed from place card
    await expect(page.locator('.badge:has-text("Thai")')).not.toBeVisible();
    // Place still exists
    await expect(page.locator('text=Test')).toBeVisible();
  });
});
```

## Out of Scope

1. **Category Icons** - Only colors, no custom icons
2. **Category Sorting** - Always alphabetical, no custom order
3. **Category Groups** - No hierarchical categories
4. **Category Sharing** - Each user has isolated categories

## Success Metrics

- [ ] Average 6-8 categories per active user
- [ ] 100% of users keep at least 2 default categories
- [ ] < 2% duplicate submission attempts
- [ ] Category CRUD operations < 200ms response time

---

**Version:** 1.0
**Last Updated:** February 9, 2026
**Dependencies:** Authentication (PRP-13)
**Related PRPs:** PRP-01 (Places), PRP-06 (Filtering)
