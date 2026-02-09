# PRP-10: Export & Import (Data Backup)

## Feature Overview

Export & Import provides comprehensive data backup and restoration capabilities for users' entire collection of places, dishes, categories, and tags. The feature uses JSON format for maximum compatibility and human readability, supports ID remapping to prevent conflicts, and preserves all relationships between entities. This enables safe backups, device transfers, data sharing, and disaster recovery.

**Key Capabilities:**
- One-click JSON export of all user data
- Complete data restoration from JSON backup
- Automatic ID remapping on import (prevents conflicts)
- Relationship preservation (places→dishes, categories, tags)
- Data validation on import
- User data isolation (import only affects own account)
- Timestamp regeneration (Singapore timezone)
- Duplicate handling (no automatic deduplication)

## User Stories

### Primary Users
1. **Backup-Conscious User** - Someone who wants regular data backups
2. **Device Migrator** - User switching phones or computers
3. **Data Sharer** - Person sharing place lists with friends
4. **Cautious Editor** - User backing up before bulk changes

### User Stories

**As a backup-conscious user**, I want to:
- Export my data weekly for safekeeping
- Store backups in cloud storage (Google Drive, Dropbox)
- Restore if I accidentally delete places
- Have peace of mind about data safety
- Download human-readable backup files

**As a device migrator**, I want to:
- Export from old phone/computer
- Import to new device seamlessly
- Transfer all places, dishes, categories, tags
- Maintain all relationships intact
- Complete migration in < 5 minutes

**As a data sharer**, I want to:
- Share my curated place list with friends
- Let friends import into their own accounts
- Each person maintains separate edits after import
- Share favorites lists for specific areas
- Export subsets (future enhancement)

**As a cautious editor**, I want to:
- Backup before major changes
- Delete experiment safely knowing I can restore
- Try different category organizations
- Rollback if changes don't work
- Maintain version history manually

## User Flow

### Exporting Data (Regular Backup)

```
1. User opens Settings or menu
2. Clicks "⬇ Export Data" button
3. Modal confirms export details:
   - 25 places
   - 68 dishes
   - 8 categories
   - 6 tags
   - File format: JSON
4. User clicks "Download Export"
5. Browser downloads: eatwhatleh_backup_2026-02-09.json
6. Success message: "Data exported successfully!"
7. File saved to Downloads folder
8. User moves to cloud storage for safekeeping
```

### Importing Data (New Device)

```
Scenario: User got new phone, wants all data

1. User logs in on new device (WebAuthn with passkey sync)
2. Sees empty place list
3. Clicks "⬆ Import Data" button
4. File picker opens
5. User selects: eatwhatleh_backup_2026-02-09.json
6. File uploads and validates
7. Preview modal shows:
   "Ready to import:
   - 25 places
   - 68 dishes
   - 8 categories
   - 6 tags
   
   This will ADD to your current data (0 places).
   Duplicates may be created if you import twice."
8. User clicks "Confirm Import"
9. Progress indicator shows
10. Import completes (2-3 seconds)
11. Success: "Imported 25 places, 68 dishes!"
12. Page refreshes showing all data
13. All relationships intact (dishes linked to places)
```

### Backup Before Bulk Delete

```
Scenario: User wants to clean up old places

1. User has 50 places, wants to delete 20
2. First: Clicks "Export Data"
3. Downloads backup: eatwhatleh_backup_before_cleanup.json
4. Confirms export successful
5. Now comfortable deleting places
6. Deletes 20 places one by one
7. Realizes deleted wrong place accidentally
8. Clicks "Import Data"
9. Selects backup file
10. WARNING: "You have 30 places. Import will ADD 50 more = 80 total"
11. User cancels
12. Instead: Manually deletes all places first
13. Then imports backup (restores to original 50)
14. Carefully deletes correct places
```

### Sharing Place List with Friend

```
Person A has great food list, wants to share with Person B

Person A:
1. Exports data → food_recommendations.json
2. Sends file to Person B (email, messaging app)

Person B:
1. Receives file
2. Opens EatWhatLeh (own account)
3. Clicks "Import Data"
4. Selects food_recommendations.json
5. Sees preview: "15 places, 32 dishes"
6. Clicks "Confirm Import"
7. Import creates NEW places in Person B's account
8. IDs remapped (Person B's IDs ≠ Person A's IDs)
9. Both users now have same places
10. Future edits independent (no sync)
```

### Handling Import Errors

```
Scenario: Corrupt file or wrong format

1. User clicks "Import Data"
2. Selects random_file.txt (not JSON)
3. Validation fails immediately
4. Error: "Invalid file format. Must be JSON."
5. Upload rejected

Scenario: Modified JSON with errors

1. User edited backup file manually
2. Introduces JSON syntax error (missing comma)
3. Import starts
4. Parse error caught
5. Error: "Invalid JSON structure. Check file."
6. Rollback (no partial import)
7. Original data unchanged
```

## Technical Requirements

### JSON File Format

```json
{
  "export_version": "1.0",
  "exported_at": "2026-02-09T15:30:00+08:00",
  "exported_by_user_id": 123,
  "places": [
    {
      "name": "Som Tam Thai",
      "address": "123 Orchard Rd",
      "lat": 1.3048,
      "lng": 103.8318,
      "price_level": "low",
      "notes": "Best papaya salad",
      "google_place_id": "ChIJxyz123",
      "categories": ["Thai", "Halal"],
      "dishes": [
        {
          "name": "Pad Thai",
          "description": "Classic rice noodles",
          "tags": ["Halal", "Vegetarian"]
        },
        {
          "name": "Green Curry",
          "description": "Spicy coconut curry",
          "tags": ["Halal"]
        }
      ]
    },
    {
      "name": "Italian Bistro",
      "address": "456 Somerset Rd",
      "lat": 1.3012,
      "lng": 103.8390,
      "price_level": "medium",
      "notes": null,
      "google_place_id": null,
      "categories": ["Italian"],
      "dishes": [
        {
          "name": "Margherita Pizza",
          "description": "Classic tomato and mozzarella",
          "tags": ["Vegetarian"]
        }
      ]
    }
  ],
  "categories": [
    { "name": "Thai", "color": "orange" },
    { "name": "Italian", "color": "red" },
    { "name": "Halal", "color": "green" }
  ],
  "tags": [
    { "name": "Halal", "color": "green" },
    { "name": "Vegetarian", "color": "lime" },
    { "name": "Vegan", "color": "emerald" }
  ]
}
```

### TypeScript Types

```typescript
// lib/export-import.ts
export interface ExportData {
  export_version: string;
  exported_at: string;  // ISO 8601 with timezone
  exported_by_user_id: number;
  places: ExportPlace[];
  categories: ExportCategory[];
  tags: ExportTag[];
}

export interface ExportPlace {
  name: string;
  address: string | null;
  lat: number | null;
  lng: number | null;
  price_level: 'low' | 'medium' | 'high';
  notes: string | null;
  google_place_id: string | null;
  categories: string[];  // Category names (not IDs)
  dishes: ExportDish[];
}

export interface ExportDish {
  name: string;
  description: string | null;
  tags: string[];  // Tag names (not IDs)
}

export interface ExportCategory {
  name: string;
  color: string;
}

export interface ExportTag {
  name: string;
  color: string;
}

export interface ImportResult {
  success: boolean;
  places_imported: number;
  dishes_imported: number;
  categories_imported: number;
  tags_imported: number;
  errors?: string[];
}

export interface ImportValidationError {
  field: string;
  message: string;
  context?: any;
}
```

### API Endpoints

#### GET /api/places/export
**Purpose:** Export all user data as JSON

**Response:**
```typescript
{
  export_version: "1.0",
  exported_at: string,
  exported_by_user_id: number,
  places: ExportPlace[],
  categories: ExportCategory[],
  tags: ExportTag[]
}
```

**Implementation:**
```typescript
// app/api/places/export/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { getSession } from '@/lib/auth';
import { placeDB, categoryDB, tagDB, dishDB } from '@/lib/db';
import { getSingaporeNow } from '@/lib/timezone';

export async function GET(request: NextRequest) {
  const session = await getSession();
  if (!session) {
    return NextResponse.json({ error: 'Not authenticated' }, { status: 401 });
  }

  try {
    // Get all user's data
    const places = placeDB.getPlacesWithCategoriesAndDishes(session.userId);
    const categories = categoryDB.getAll(session.userId);
    const tags = tagDB.getAll(session.userId);

    // Transform to export format
    const exportData: ExportData = {
      export_version: '1.0',
      exported_at: getSingaporeNow().toISOString(),
      exported_by_user_id: session.userId,
      places: places.map(place => ({
        name: place.name,
        address: place.address,
        lat: place.lat,
        lng: place.lng,
        price_level: place.price_level,
        notes: place.notes,
        google_place_id: place.google_place_id,
        categories: place.categories.map(c => c.name),
        dishes: place.dishes.map(dish => ({
          name: dish.name,
          description: dish.description,
          tags: dish.tags.map(t => t.name)
        }))
      })),
      categories: categories.map(c => ({
        name: c.name,
        color: c.color
      })),
      tags: tags.map(t => ({
        name: t.name,
        color: t.color
      }))
    };

    // Set filename in response header
    const filename = `eatwhatleh_backup_${getSingaporeNow().toISOString().split('T')[0]}.json`;
    
    return NextResponse.json(exportData, {
      headers: {
        'Content-Disposition': `attachment; filename="${filename}"`,
        'Content-Type': 'application/json'
      }
    });
  } catch (error) {
    console.error('Export error:', error);
    return NextResponse.json(
      { error: 'Failed to export data' },
      { status: 500 }
    );
  }
}
```

#### POST /api/places/import
**Purpose:** Import data from JSON backup

**Request Body:** JSON matching ExportData format

**Response:**
```typescript
{
  success: boolean;
  places_imported: number;
  dishes_imported: number;
  categories_imported: number;
  tags_imported: number;
  errors?: string[];
}
```

**Implementation:**
```typescript
// app/api/places/import/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { getSession } from '@/lib/auth';
import { placeDB, categoryDB, tagDB, dishDB } from '@/lib/db';
import { getSingaporeNow } from '@/lib/timezone';
import type { ExportData, ImportResult } from '@/lib/export-import';

export async function POST(request: NextRequest) {
  const session = await getSession();
  if (!session) {
    return NextResponse.json({ error: 'Not authenticated' }, { status: 401 });
  }

  try {
    const importData: ExportData = await request.json();

    // Validate structure
    if (!importData.places || !Array.isArray(importData.places)) {
      return NextResponse.json(
        { error: 'Invalid import data: missing places array' },
        { status: 400 }
      );
    }

    const result: ImportResult = {
      success: true,
      places_imported: 0,
      dishes_imported: 0,
      categories_imported: 0,
      tags_imported: 0,
      errors: []
    };

    // Step 1: Import/get categories (by name, case-sensitive)
    const categoryMap = new Map<string, number>();  // name → new ID
    
    for (const catData of importData.categories || []) {
      let category = categoryDB.getByName(session.userId, catData.name);
      if (!category) {
        category = categoryDB.create({
          user_id: session.userId,
          name: catData.name,
          color: catData.color
        });
        result.categories_imported++;
      }
      categoryMap.set(catData.name, category.id);
    }

    // Step 2: Import/get tags (by name, case-sensitive)
    const tagMap = new Map<string, number>();  // name → new ID
    
    for (const tagData of importData.tags || []) {
      let tag = tagDB.getByName(session.userId, tagData.name);
      if (!tag) {
        tag = tagDB.create({
          user_id: session.userId,
          name: tagData.name,
          color: tagData.color
        });
        result.tags_imported++;
      }
      tagMap.set(tagData.name, tag.id);
    }

    // Step 3: Import places and dishes
    for (const placeData of importData.places) {
      try {
        // Create place
        const categoryIds = placeData.categories
          .map(name => categoryMap.get(name))
          .filter((id): id is number => id !== undefined);

        const place = placeDB.create({
          user_id: session.userId,
          name: placeData.name,
          address: placeData.address || undefined,
          lat: placeData.lat || undefined,
          lng: placeData.lng || undefined,
          price_level: placeData.price_level,
          notes: placeData.notes || undefined,
          google_place_id: placeData.google_place_id || undefined,
          category_ids: categoryIds
        });

        result.places_imported++;

        // Create dishes for this place
        for (const dishData of placeData.dishes || []) {
          const tagIds = dishData.tags
            .map(name => tagMap.get(name))
            .filter((id): id is number => id !== undefined);

          dishDB.create({
            place_id: place.id,
            name: dishData.name,
            description: dishData.description || undefined,
            tag_ids: tagIds
          });

          result.dishes_imported++;
        }
      } catch (error: any) {
        result.errors?.push(`Failed to import place "${placeData.name}": ${error.message}`);
        result.success = false;
      }
    }

    return NextResponse.json(result);
  } catch (error: any) {
    console.error('Import error:', error);
    return NextResponse.json(
      { 
        error: 'Failed to import data',
        details: error.message 
      },
      { status: 500 }
    );
  }
}
```

### Database Operations

```typescript
// lib/db.ts - additional helpers
export const categoryDB = {
  // ... existing methods
  
  getByName(userId: number, name: string): Category | undefined {
    const stmt = db.prepare(`
      SELECT * FROM categories
      WHERE user_id = ? AND name = ?
    `);
    return stmt.get(userId, name) as Category | undefined;
  }
};

export const tagDB = {
  // ... existing methods
  
  getByName(userId: number, name: string): Tag | undefined {
    const stmt = db.prepare(`
      SELECT * FROM tags
      WHERE user_id = ? AND name = ?
    `);
    return stmt.get(userId, name) as Tag | undefined;
  }
};
```

## UI Components

### Export Button

```tsx
// components/ExportButton.tsx
import { useState } from 'react';

export function ExportButton() {
  const [loading, setLoading] = useState(false);

  const handleExport = async () => {
    setLoading(true);
    try {
      const response = await fetch('/api/places/export');
      if (!response.ok) throw new Error('Export failed');

      const blob = await response.blob();
      const url = window.URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `eatwhatleh_backup_${new Date().toISOString().split('T')[0]}.json`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      window.URL.revokeObjectURL(url);

      alert('Data exported successfully!');
    } catch (error) {
      alert('Export failed. Please try again.');
      console.error(error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <button
      onClick={handleExport}
      disabled={loading}
      className="flex items-center space-x-2 px-4 py-3 bg-green-500 text-white rounded-lg hover:bg-green-600 disabled:opacity-50"
    >
      <span>⬇</span>
      <span>{loading ? 'Exporting...' : 'Export Data'}</span>
    </button>
  );
}
```

### Import Button & Modal

```tsx
// components/ImportModal.tsx
import { useState } from 'react';

interface ImportModalProps {
  isOpen: boolean;
  onClose: () => void;
  onSuccess: () => void;
}

export function ImportModal({ isOpen, onClose, onSuccess }: ImportModalProps) {
  const [file, setFile] = useState<File | null>(null);
  const [preview, setPreview] = useState<any>(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const handleFileSelect = async (e: React.ChangeEvent<HTMLInputElement>) => {
    const selectedFile = e.target.files?.[0];
    if (!selectedFile) return;

    setFile(selectedFile);
    setError(null);

    // Read and preview file
    try {
      const text = await selectedFile.text();
      const data = JSON.parse(text);
      setPreview({
        places: data.places?.length || 0,
        dishes: data.places?.reduce((sum: number, p: any) => sum + (p.dishes?.length || 0), 0) || 0,
        categories: data.categories?.length || 0,
        tags: data.tags?.length || 0
      });
    } catch (err) {
      setError('Invalid JSON file');
      setFile(null);
    }
  };

  const handleImport = async () => {
    if (!file) return;

    setLoading(true);
    setError(null);

    try {
      const text = await file.text();
      const data = JSON.parse(text);

      const response = await fetch('/api/places/import', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: text
      });

      if (!response.ok) {
        const errorData = await response.json();
        throw new Error(errorData.error || 'Import failed');
      }

      const result = await response.json();

      if (result.success) {
        alert(`Imported successfully!\n${result.places_imported} places\n${result.dishes_imported} dishes`);
        onSuccess();
        onClose();
      } else {
        setError(`Import completed with errors:\n${result.errors?.join('\n')}`);
      }
    } catch (err: any) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  if (!isOpen) return null;

  return (
    <div className="fixed inset-0 bg-black/50 flex items-center justify-center p-4 z-50">
      <div className="bg-white dark:bg-gray-800 rounded-lg max-w-md w-full p-6">
        <h2 className="text-2xl font-bold mb-4">Import Data</h2>

        <div className="space-y-4">
          {/* File Input */}
          <div>
            <label className="block text-sm font-medium mb-2">
              Select backup file
            </label>
            <input
              type="file"
              accept=".json"
              onChange={handleFileSelect}
              className="w-full p-2 border rounded"
            />
          </div>

          {/* Preview */}
          {preview && (
            <div className="p-4 bg-blue-50 dark:bg-blue-900/20 rounded">
              <h3 className="font-semibold mb-2">Ready to import:</h3>
              <ul className="text-sm space-y-1">
                <li>✓ {preview.places} places</li>
                <li>✓ {preview.dishes} dishes</li>
                <li>✓ {preview.categories} categories</li>
                <li>✓ {preview.tags} tags</li>
              </ul>
              <p className="text-xs text-gray-600 dark:text-gray-400 mt-3">
                ⚠️ This will ADD to your current data. Duplicates may be created.
              </p>
            </div>
          )}

          {/* Error */}
          {error && (
            <div className="p-3 bg-red-50 dark:bg-red-900/20 text-red-800 dark:text-red-200 rounded text-sm">
              {error}
            </div>
          )}

          {/* Actions */}
          <div className="flex space-x-3">
            <button
              onClick={handleImport}
              disabled={!file || loading}
              className="flex-1 px-4 py-3 bg-blue-500 text-white rounded-lg hover:bg-blue-600 disabled:opacity-50 disabled:cursor-not-allowed"
            >
              {loading ? 'Importing...' : 'Confirm Import'}
            </button>
            <button
              onClick={onClose}
              className="px-4 py-3 border rounded-lg hover:bg-gray-50 dark:hover:bg-gray-700"
            >
              Cancel
            </button>
          </div>
        </div>
      </div>
    </div>
  );
}
```

### Mobile Optimization

```css
/* Touch-friendly file input */
input[type="file"] {
  padding: 12px;
  font-size: 16px;  /* Prevent iOS zoom */
  touch-action: manipulation;
}

/* Modal full-screen on small devices */
@media (max-width: 480px) {
  .import-modal {
    width: 100%;
    height: 100%;
    max-width: none;
    border-radius: 0;
  }
}

/* Large action buttons for mobile */
.import-modal button {
  min-height: 48px;
}
```

## Edge Cases

### 1. Empty Export
**Scenario:** User has no places/dishes
**Handling:**
- Export still creates valid JSON
- Empty arrays for places, dishes
- Still exports categories and tags
- File size minimal (~200 bytes)

### 2. Large Export (1000+ Places)
**Scenario:** Power user with massive collection
**Handling:**
- No pagination, export all at once
- May take 5-10 seconds
- Show progress indicator
- File size ~500KB-2MB (acceptable)
- Browser handles download automatically

### 3. Corrupted JSON File
**Scenario:** File edited manually, syntax broken
**Handling:**
- JSON.parse() throws error
- Catch and show: "Invalid JSON file"
- No database changes made
- Suggest re-export clean backup

### 4. Import Duplicate Categories/Tags
**Scenario:** Import contains existing category names
**Handling:**
- Check by name (case-sensitive)
- If exists, use existing ID
- Don't create duplicate
- Silently handles matching

### 5. Import Twice Accidentally
**Scenario:** User imports same file twice
**Handling:**
- No duplicate detection in MVP
- Second import creates duplicates
- Warning in UI: "This will ADD to existing data"
- User responsible for avoiding double-import

### 6. Missing Required Fields
**Scenario:** JSON missing place name or price_level
**Handling:**
- Validation catches before DB insert
- Add to result.errors array
- Skip that place, continue with others
- Partial import succeeds

### 7. Import to Empty Account
**Scenario:** New user imports friend's data
**Handling:**
- Works perfectly (intended use case)
- No conflicts since account empty
- All IDs assigned fresh
- Complete data transfer

### 8. Cross-Version Import
**Scenario:** JSON from future app version (v2.0)
**Handling:**
- Check export_version field
- If unsupported, reject with warning
- Suggest updating app
- Prevent data corruption

### 9. Network Failure During Import
**Scenario:** Connection drops mid-import
**Handling:**
- API route uses database transactions (if applicable)
- Rollback on error
- Show error message
- User can retry

### 10. Special Characters in Names
**Scenario:** Place names with emoji, accents, CJK characters
**Handling:**
- JSON handles UTF-8 naturally
- SQLite stores UTF-8
- No encoding issues
- Full international support

## Acceptance Criteria

### Functional Requirements
- [ ] Export creates valid JSON file
- [ ] Export includes all places, dishes, categories, tags
- [ ] Import parses and validates JSON
- [ ] Import creates new records with remapped IDs
- [ ] Import preserves all relationships
- [ ] Timestamps regenerated on import
- [ ] Partial import succeeds if some records fail
- [ ] Import to empty account works

### UI/UX Requirements
- [ ] Export button prominent and clear
- [ ] Import button shows file picker
- [ ] Preview shows counts before import
- [ ] Warning about duplicates displayed
- [ ] Success messages show import counts
- [ ] Error messages actionable
- [ ] Loading states during export/import

### Data Integrity Requirements
- [ ] IDs remapped correctly
- [ ] Category/tag matching by name (case-sensitive)
- [ ] Dishes linked to correct places
- [ ] Tags linked to correct dishes
- [ ] No orphaned records
- [ ] No foreign key violations

### File Format Requirements
- [ ] Valid JSON with UTF-8 encoding
- [ ] Human-readable structure
- [ ] export_version field included
- [ ] Timestamps in ISO 8601 format
- [ ] Null values handled correctly

### Error Handling Requirements
- [ ] Invalid JSON detected and rejected
- [ ] Missing required fields logged
- [ ] Partial failures don't corrupt database
- [ ] User-friendly error messages
- [ ] Admin logging for debug

## Testing Requirements

### Unit Tests

```typescript
// lib/export-import.test.ts
describe('Export/Import', () => {
  test('exports valid JSON structure', async () => {
    const exported = await exportUserData(userId);
    
    expect(exported).toHaveProperty('export_version');
    expect(exported).toHaveProperty('exported_at');
    expect(exported).toHaveProperty('places');
    expect(Array.isArray(exported.places)).toBe(true);
  });

  test('remaps IDs on import', async () => {
    const exportData = { /* ... */ };
    const result = await importUserData(userId, exportData);
    
    expect(result.success).toBe(true);
    expect(result.places_imported).toBeGreaterThan(0);
    
    // Verify new IDs are different from export
    const importedPlaces = placeDB.getAll(userId);
    // IDs will be auto-incremented, not matching original
  });

  test('handles duplicate category names', async () => {
    categoryDB.create({ user_id: userId, name: 'Thai', color: 'orange' });
    
    const exportData = {
      categories: [{ name: 'Thai', color: 'orange' }],
      places: [],
      tags: []
    };
    
    const result = await importUserData(userId, exportData);
    
    expect(result.categories_imported).toBe(0);  // Used existing
    const categories = categoryDB.getAll(userId);
    expect(categories.filter(c => c.name === 'Thai')).toHaveLength(1);
  });

  test('validates required fields', async () => {
    const invalidData = {
      places: [
        { name: 'Place', /* missing price_level */ }
      ]
    };
    
    await expect(importUserData(userId, invalidData)).rejects.toThrow();
  });
});
```

### E2E Tests (Playwright)

```typescript
// tests/10-export-import.spec.ts
import { test, expect } from '@playwright/test';
import { authenticate, createPlace } from './helpers';
import * as fs from 'fs';
import * as path from 'path';

test.describe('Export & Import', () => {
  test.beforeEach(async ({ page }) => {
    await authenticate(page);
  });

  test('exports data as JSON file', async ({ page }) => {
    await createPlace(page, { name: 'Test Place', price_level: 'low' });
    
    const downloadPromise = page.waitForEvent('download');
    await page.click('button:has-text("Export Data")');
    const download = await downloadPromise;
    
    expect(download.suggestedFilename()).toMatch(/eatwhatleh_backup_.*\.json/);
    
    const filePath = path.join(__dirname, 'temp', download.suggestedFilename());
    await download.saveAs(filePath);
    
    const content = fs.readFileSync(filePath, 'utf-8');
    const data = JSON.parse(content);
    
    expect(data).toHaveProperty('export_version');
    expect(data.places).toHaveLength(1);
    expect(data.places[0].name).toBe('Test Place');
    
    fs.unlinkSync(filePath);  // Cleanup
  });

  test('imports data from JSON file', async ({ page }) => {
    const importData = {
      export_version: '1.0',
      exported_at: new Date().toISOString(),
      exported_by_user_id: 1,
      places: [
        {
          name: 'Imported Place',
          price_level: 'medium',
          categories: [],
          dishes: []
        }
      ],
      categories: [],
      tags: []
    };
    
    const filePath = path.join(__dirname, 'temp', 'import_test.json');
    fs.writeFileSync(filePath, JSON.stringify(importData));
    
    await page.click('button:has-text("Import Data")');
    await page.setInputFiles('input[type="file"]', filePath);
    await page.click('button:has-text("Confirm Import")');
    
    await expect(page.locator('text=Imported successfully')).toBeVisible();
    await expect(page.locator('text=Imported Place')).toBeVisible();
    
    fs.unlinkSync(filePath);  // Cleanup
  });

  test('shows preview before import', async ({ page }) => {
    const importData = {
      places: [{ name: 'P1', price_level: 'low', categories: [], dishes: [{ name: 'D1', tags: [] }, { name: 'D2', tags: [] }] }],
      categories: [{ name: 'C1', color: 'red' }],
      tags: [{ name: 'T1', color: 'green' }]
    };
    
    const filePath = path.join(__dirname, 'temp', 'preview_test.json');
    fs.writeFileSync(filePath, JSON.stringify(importData));
    
    await page.click('button:has-text("Import Data")');
    await page.setInputFiles('input[type="file"]', filePath);
    
    await expect(page.locator('text=1 places')).toBeVisible();
    await expect(page.locator('text=2 dishes')).toBeVisible();
    await expect(page.locator('text=1 categories')).toBeVisible();
    await expect(page.locator('text=1 tags')).toBeVisible();
    
    fs.unlinkSync(filePath);
  });

  test('rejects invalid JSON', async ({ page }) => {
    const filePath = path.join(__dirname, 'temp', 'invalid.json');
    fs.writeFileSync(filePath, 'not valid json{');
    
    await page.click('button:has-text("Import Data")');
    await page.setInputFiles('input[type="file"]', filePath);
    
    await expect(page.locator('text=Invalid JSON')).toBeVisible();
    
    fs.unlinkSync(filePath);
  });

  test('mobile: file input accessible', async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 667 });
    
    await page.click('button:has-text("Import Data")');
    
    const fileInput = page.locator('input[type="file"]');
    await expect(fileInput).toBeVisible();
    
    const box = await fileInput.boundingBox();
    expect(box?.height).toBeGreaterThanOrEqual(44);
  });
});
```

## Out of Scope

1. **Automatic Backup** - No scheduled backups
2. **Cloud Sync** - No automatic cloud storage
3. **Selective Export** - Can't export subset of places
4. **Merge Algorithm** - No smart duplicate detection
5. **Version Control** - No historical backup tracking
6. **Encrypted Backups** - Plain JSON only
7. **CSV Export** - JSON only (CSV future enhancement)
8. **Auto-Deduplication** - User manages duplicates manually

## Success Metrics

### Usage Metrics
- [ ] 30%+ of users export data at least once
- [ ] 10%+ of users import data
- [ ] Average 1-2 exports per month per active user
- [ ] 90%+ of imports successful

### Data Integrity Metrics
- [ ] 100% of exports create valid JSON
- [ ] 95%+ of imports complete successfully
- [ ] 0% data corruption incidents
- [ ] All relationships preserved in 100% of imports

### User Experience Metrics
- [ ] Export completes in < 5 seconds
- [ ] Import completes in < 10 seconds
- [ ] < 2% of users report issues
- [ ] 85%+ understand how to use feature

---

**Version:** 1.0
**Last Updated:** February 9, 2026
**Dependencies:** Places (PRP-01), Categories (PRP-02), Dishes (PRP-03), Tags (PRP-04)
**Related PRPs:** All (data backup for entire system)
