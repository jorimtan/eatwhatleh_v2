# EatWhatLeh - Comprehensive User Guide

## Table of Contents
1. [Authentication](#1-authentication)
2. [Adding Places](#2-adding-places)
3. [Managing Categories](#3-managing-categories)
4. [Adding Dishes](#4-adding-dishes)
5. [Managing Tags](#5-managing-tags)
6. [Random Picker - Core Feature](#6-random-picker---core-feature)
7. [Filtering Options](#7-filtering-options)
8. [Distance Calculation](#8-distance-calculation)
9. [Price Levels](#9-price-levels)
10. [Google Maps Integration](#10-google-maps-integration)
11. [Managing Places & Dishes](#11-managing-places--dishes)
12. [Export & Import](#12-export--import)
13. [Search Functionality](#13-search-functionality)
14. [Dark Mode](#14-dark-mode)
15. [Tips & Best Practices](#tips--best-practices)
16. [Troubleshooting](#troubleshooting)

---

## Overview

**EatWhatLeh** is a mobile-first meal decision app designed to solve the age-old question: "What should we eat?"

### Key Highlights
- 🍽️ **Random meal picker** with smart filtering
- 📱 **Mobile-optimized** for on-the-go decisions
- 🔐 **Passwordless authentication** via WebAuthn/Passkeys
- 🗺️ **GPS-based distance** calculation
- 🏷️ **Custom categories & dietary tags**
- 🌙 **Responsive design** with dark mode

### Mobile-First Design
This application is **optimized for mobile browsers** to support real-world use cases:
- Make quick decisions while out with friends
- Use GPS location for nearby place filtering
- Touch-friendly interface with large tap targets
- Works seamlessly on iOS Safari, Android Chrome, and other mobile browsers
- Add to home screen for app-like experience

### Supported Platforms
- ✅ **Mobile browsers**: iOS Safari 14+, Chrome Mobile, Firefox Mobile, Samsung Internet
- ✅ **Desktop browsers**: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- ✅ **Tablets**: Full support on iPad, Android tablets

---

## 1. Authentication

### What It Does
The app uses modern **WebAuthn/Passkeys** authentication for secure, passwordless access to your saved places and dishes.

### How to Use
- **Register**: Enter a username and use your device's biometric authentication (fingerprint, face ID) or security key
- **Login**: Select your username and authenticate with your passkey
- **Logout**: Click the "Logout" button in the top-right corner

### Benefits
- ✅ No passwords to remember
- ✅ More secure than traditional passwords
- ✅ Works across devices with passkey sync
- ✅ Uses Singapore timezone for all date/time operations
- ✅ Personal place list not shared with other users

### Important Notes
- Each user has their own private collection of places and dishes
- Categories and tags are customizable per user
- Your data is isolated from other users

---

## 2. Adding Places

### What It Does
Create eating places with names, addresses, optional location data, price levels, and notes.

### How to Use
1. Click **"Add New Place"** button
2. Fill in the form:
   - **Name** (required): Restaurant or food court name
   - **Address** (optional): Full address
   - **Latitude/Longitude** (optional): For distance calculations
   - **Price Level**: Low, Medium, or High
   - **Notes** (optional): Additional information
   - **Categories**: Select one or more (thai, italian, korean, japanese, etc.)
3. Click **"Save"** to add the place

### Key Features
- Name is required (cannot be empty or whitespace)
- Multiple categories can be assigned to one place
- Lat/lng coordinates enable distance-based filtering
- Price levels help filter by budget
- All places are sorted alphabetically by default

### Form Location
Accessible via prominent "Add New Place" button on the main page

### Visual Display
Each place card shows:
- Place name in bold
- Address (if provided)
- Category badges (color-coded)
- Price level indicator (💰 symbols)
- Distance from you (if location enabled)
- Notes preview
- Edit and Delete buttons

---

## 3. Managing Categories

### What It Does
Organize places by cuisine type with customizable categories, each with distinct color coding.

### Default Categories

| Category | Color | Example Places |
|----------|-------|----------------|
| **Thai** | 🟢 Green | Thai restaurants, street food |
| **Italian** | 🔴 Red | Pizza, pasta restaurants |
| **Korean** | 🟡 Yellow | Korean BBQ, bibimbap spots |
| **Japanese** | 🔵 Blue | Sushi, ramen shops |

### How to Use
- **Assign categories** when creating/editing a place
- **Filter by category** using the category filter checkboxes
- **Create custom categories** via "Manage Categories" button
- **Edit category names** to match your preferences
- **Delete unused categories** (won't affect existing places)

### Creating Custom Categories
1. Click **"Manage Categories"** button
2. Enter new category name
3. Click **"Add Category"**
4. New category appears in the dropdown when adding places

### Visual Indicators
- Each category has a unique color-coded badge
- Badge appears on place cards
- Multiple badges shown if place has multiple categories
- Colors adapt automatically in dark mode

### Use Cases
- Organize by cuisine (Chinese, Indian, Western, Malay)
- Organize by meal type (Breakfast, Lunch, Dinner)
- Organize by location area (Downtown, Airport, Suburb)
- Mix and match as needed

---

## 4. Adding Dishes

### What It Does
Track specific menu items at each place with descriptions and dietary tags.

### How to Use
1. Click on a place card to expand details
2. Click **"Add Dish"** button within the place
3. Fill in the form:
   - **Name** (required): Dish name (e.g., "Pad Thai", "Margherita Pizza")
   - **Description** (optional): Ingredients, preparation notes
   - **Tags**: Select dietary tags (halal, vegan, vegetarian, etc.)
4. Click **"Save"** to add the dish

### Key Features
- Unlimited dishes per place
- Multiple tags per dish
- Dishes help with dietary filtering
- Descriptions provide helpful details for group decisions

### Visual Display
Each dish shows:
- Dish name
- Description (if provided)
- Tag badges (color-coded)
- Edit and Delete buttons

### Why Add Dishes?
- **Dietary restrictions**: Filter for halal, vegan, vegetarian options
- **Favorites memory**: Remember what you loved
- **Group decisions**: Know what options exist before going
- **Allergies**: Note dishes to avoid

---

## 5. Managing Tags

### What It Does
Label dishes with dietary and preference information using customizable tags.

### Default Tags

| Tag | Color | Use Case |
|-----|-------|----------|
| **Halal** | 🟢 Green | Muslim-friendly options |
| **Vegan** | 🟣 Purple | Plant-based only |
| **Vegetarian** | 🟡 Yellow | No meat/seafood |

### How to Use
- **Assign tags** when creating/editing dishes
- **Filter by tags** to find suitable options for dietary needs
- **Create custom tags** via "Manage Tags" button
- **Edit tag names** to match your needs
- **Delete unused tags** (won't affect existing dishes)

### Creating Custom Tags
1. Click **"Manage Tags"** button
2. Enter new tag name
3. Click **"Add Tag"**
4. New tag appears in the dropdown when adding dishes

### Common Custom Tags
- Gluten-free
- Dairy-free
- Nut-free
- Spicy
- Non-spicy
- Seafood
- Beef-free
- Pork-free

### Visual Indicators
- Each tag has a unique color-coded badge
- Badge appears on dish items
- Multiple badges shown if dish has multiple tags
- Colors adapt automatically in dark mode

---

## 6. Random Picker - Core Feature

### What It Does
**The main purpose of this app**: Randomly selects a place to eat when your group can't decide!

### The Problem It Solves
> "What should we eat for lunch?"
> 
> "I don't know, you decide."
> 
> "No, you decide!"

Sound familiar? EatWhatLeh solves this by making a random, fair selection for you.

### How to Use

#### Basic Usage (No Filters)
1. Go to the main page
2. Click the large **"Pick for Me!"** button
3. App randomly selects from ALL your saved places
4. Results show: place name, address, categories, and available dishes

#### With Filters (Recommended)
1. **Select categories**: Check boxes for desired cuisines (e.g., Thai + Japanese)
2. **Select tags**: Check boxes for dietary needs (e.g., Halal + Vegetarian)
3. **Select distance**: Choose Near, Medium, or Far
4. **Select price**: Choose Low, Medium, or High
5. Click **"Pick for Me!"**
6. App randomly picks from places matching ALL selected filters

### Filter Logic

**Important**: Multiple filters combine with **AND logic** (all conditions must be met)

Example:
- Selected: Thai + Japanese + Halal + Near + Low price
- Result: Random place that is:
  - (Thai OR Japanese) cuisine AND
  - Has at least one Halal dish AND
  - Within 2km of your location AND
  - Low price level

### Visual Results Display
When a place is picked, you see:
- ✨ Place name (large, prominent)
- 📍 Address
- 🏷️ Category badges
- 💰 Price level
- 📏 Distance from you
- 🍽️ Available dishes (with tags)
- 📝 Notes (if any)

### Button States
- **Blue button**: Ready to pick (filters applied)
- **Disabled/Gray**: No places match current filters
- **Loading**: Picking in progress (animated)

### Use Cases
- **Group lunch decisions**: Everyone picks one filter, let the app decide
- **Date night**: Filter by price and distance, surprise yourselves
- **New discoveries**: Filter by unvisited categories
- **Dietary needs**: Filter for halal/vegan options only
- **Quick decisions**: No filters, just hit pick!

---

## 7. Filtering Options

### What It Does
Narrow down your place selection based on multiple criteria before using the random picker.

### Filter Categories

#### 1. Category Filter
**Purpose**: Filter by cuisine type

**How to Use**:
- Check boxes for desired cuisines
- Multiple selections = OR logic (Thai OR Italian)
- Uncheck all = include all categories

**Visual**: Checkbox list with category names and color badges

#### 2. Tag Filter (Dish-Level)
**Purpose**: Filter places that have dishes with specific dietary tags

**How to Use**:
- Check boxes for dietary requirements
- Multiple selections = OR logic (Halal OR Vegan)
- Place must have at least ONE dish with matching tags
- Uncheck all = ignore dietary filters

**Important**: Tag filter looks at DISHES, not places. A place appears if any of its dishes have the selected tags.

#### 3. Distance Filter
**Purpose**: Filter by proximity to your current location

**Options**:
- **Near**: < 2km away
- **Medium**: 2-5km away
- **Far**: > 5km away

**Requirements**:
- ⚠️ Places must have latitude/longitude saved
- ⚠️ Browser location permission must be granted
- ⚠️ Places without coordinates are excluded when distance filter is active

**How to Use**:
- Check boxes for desired distances
- Multiple selections = OR logic (Near OR Medium)
- Uses Haversine formula for accurate distance calculation
- Uncheck all = ignore distance

**Visual**: Shows calculated distance on each place card (e.g., "1.3km away")

#### 4. Price Filter
**Purpose**: Filter by budget level

**Options**:
- **Low** (💰): Budget-friendly
- **Medium** (💰💰): Mid-range
- **High** (💰💰💰): Premium/Fine dining

**How to Use**:
- Check boxes for desired price levels
- Multiple selections = OR logic (Low OR Medium)
- Uncheck all = include all price levels

### Combined Filtering Example

**Scenario**: You want Thai or Japanese food, must be halal, within 2km, and budget-friendly.

**Steps**:
1. Check "Thai" and "Japanese" in Category filter
2. Check "Halal" in Tag filter
3. Check "Near" in Distance filter
4. Check "Low" in Price filter
5. Click "Pick for Me!"

**Result**: Random selection from places matching all conditions.

### Filter Counter
- Shows number of places matching current filters
- Updates in real-time as you change selections
- Format: "X places match your filters"
- Warning if 0 places match

---

## 8. Distance Calculation

### What It Does
Calculates real-time distance from your current location to saved places.

### How It Works

#### 1. Getting Your Location
- App requests browser geolocation permission
- One-time permission prompt (allow/deny)
- Your coordinates are NOT stored in database (privacy)
- Stored temporarily in browser memory during session

#### 2. Calculating Distance
- Uses **Haversine formula** for accurate earth-surface distance
- Accounts for earth's curvature (not straight-line distance)
- Results in kilometers (km)
- Updates if you move to new location

#### 3. Distance Categories

| Category | Range | Typical Travel Time |
|----------|-------|---------------------|
| **Near** | 0-2 km | 5-10 min walk, 2-5 min drive |
| **Medium** | 2-5 km | 10-15 min drive |
| **Far** | >5 km | 15+ min drive |

### Requirements for Distance Features

**For Places**:
- Must have latitude and longitude saved
- Can get coordinates from Google Maps integration
- Or manually enter from Google Maps/other sources

**For Users**:
- Must grant browser location permission
- Must have GPS/location services enabled
- Works on both desktop and mobile browsers

### Adding Coordinates to Places

#### Option 1: Google Maps Integration (Recommended)
1. Use "Search Nearby" feature
2. Select place from results
3. Coordinates automatically populated

#### Option 2: Manual Entry
1. Open Google Maps in browser
2. Search for the place
3. Right-click on location → "What's here?"
4. Copy latitude and longitude
5. Paste into place edit form

### Privacy Note
- Your location is NEVER stored permanently
- Only used for calculations during active session
- No location history tracked
- Permission can be revoked anytime in browser settings

### Visual Indicators
- Distance badge shows on each place card (e.g., "1.3km")
- Color-coded based on near/medium/far
- Updates if location changes
- Blank if no coordinates or permission denied

---

## 9. Price Levels

### What It Does
Categorize places by cost level to help with budget-based filtering and decision-making.

### Price Level Definitions

| Level | Symbol | Description | Example Cost (per person) |
|-------|--------|-------------|--------------------------|
| **Low** | 💰 | Budget-friendly, food courts, hawker stalls | SGD 5-10 |
| **Medium** | 💰💰 | Casual dining, standard restaurants | SGD 10-25 |
| **High** | 💰💰💰 | Fine dining, premium restaurants | SGD 25+ |

### How to Use

#### Setting Price Levels
1. When adding/editing a place, select price level from dropdown
2. Required field (must choose one)
3. Based on average meal cost per person

#### Filtering by Price
1. Check desired price levels in the price filter
2. Multiple selections allowed (e.g., Low + Medium)
3. Random picker only selects from checked levels
4. Uncheck all to include all prices

### Visual Indicators
- Money bag emojis (💰) on place cards
- Number of emojis = price level
- Consistent across all views
- Colors adapt in dark mode

### Tips for Assigning Price Levels

**Low (💰)**:
- Hawker centers
- Food courts
- Budget chain restaurants
- Street food stalls
- Economical options

**Medium (💰💰)**:
- Casual sit-down restaurants
- Cafe meals
- Standard chains (Pizza Hut, KFC)
- Most lunch/dinner spots

**High (💰💰💰)**:
- Fine dining establishments
- Specialty restaurants
- Premium buffets
- Upscale cafes
- Tasting menus

### Customizing Thresholds
Price level definitions are user-interpreted. Set your own thresholds based on:
- Your budget
- Local cost of living
- Group expectations
- Meal type (breakfast vs dinner)

---

## 10. Google Maps Integration

### What It Does
**Advanced Feature**: Discover nearby eating places using Google Maps API and add them to your list quickly.

### Setup Requirements

#### For Administrators
- Google Maps API key with Places API enabled
- Set environment variable: `GOOGLE_MAPS_API_KEY`
- API should have Places API (New) or Places API enabled

#### For Users
- Device location permission
- Internet connection
- No additional setup needed

### How to Use

#### Step 1: Open Search
1. Click **"Search Nearby"** button (map icon)
2. Grant location permission if prompted
3. Search panel opens

#### Step 2: Configure Search
**Radius Options**:
- 1 km (0.6 mi) - Very close
- 2 km (1.2 mi) - Walking distance (default)
- 5 km (3.1 mi) - Short drive

**Search Type** (optional):
- Restaurant (all types)
- Cafe
- Bar
- Fast food
- Specific cuisine keywords

**Filters** (optional):
- Open now only
- Minimum rating (1-5 stars)

#### Step 3: Search
1. Click **"Search"** button
2. Wait for results (typically 2-5 seconds)
3. Results display with:
   - Place name
   - Address
   - Rating (stars)
   - Price level (from Google)
   - Distance from you
   - Photo (if available)

#### Step 4: Add to Your List
1. Click **"Add This Place"** on desired result
2. Form pre-populated with:
   - Name (from Google)
   - Address (from Google)
   - Latitude/Longitude (automatic)
   - Price level (from Google price_level)
3. **Customize**:
   - Assign categories (not from Google)
   - Add notes
   - Adjust price level if needed
4. Click **"Save"**
5. Click **"Add Dishes"** to add menu items with tags

### What Gets Imported

| Data | Imported? | Notes |
|------|-----------|-------|
| Place name | ✅ Yes | As-is from Google |
| Address | ✅ Yes | Full address |
| Coordinates | ✅ Yes | Lat/lng for distance |
| Price level | ✅ Yes | Converted to Low/Med/High |
| Rating | ❌ No | Not stored (can add to notes) |
| Photos | ❌ No | Storage constraints |
| Hours | ❌ No | Can add to notes if needed |
| Phone | ❌ No | Can add to notes if needed |
| Categories | ❌ No | Must assign manually |
| Dishes | ❌ No | Must add manually |

### Google Place ID
- Stored in database for future reference
- Enables potential future features:
  - Update place info from Google
  - Link to Google Maps
  - Check current hours
  - See reviews

### Search Tips

**Finding Specific Cuisines**:
- Use keyword search: "thai", "sushi", "pizza"
- Combine with radius for nearby options
- Check "Open now" for immediate dining

**Discovering New Places**:
- Use larger radius (5km)
- Leave keyword blank for all types
- Sort by rating (mental note from results)

**Quick Adds for Common Spots**:
- Use 1km radius
- Search "restaurant" or "cafe"
- Quickly populate your list with nearby favorites

### Important Notes

⚠️ **Google Maps accuracy**:
- Data quality depends on Google's database
- Some places may have outdated info
- Verify addresses if going somewhere new

⚠️ **Categories & Dishes**:
- Google doesn't provide detailed menus
- Must manually assign categories after import
- Must manually add dishes with dietary tags

⚠️ **API Limits**:
- Most pricing tiers have request limits
- If searches fail, may have hit quota
- Contact administrator if persistent issues

### Privacy
- Your location sent to Google for search
- Required for "nearby" functionality
- One-time per search, not stored
- Google privacy policy applies

---

## 11. Managing Places & Dishes

### What It Does
Edit, update, and delete your saved places and their associated dishes.

### Managing Places

#### Viewing Place Details
1. Click on any place card to expand
2. Shows full details:
   - All categories
   - Full notes
   - All dishes
   - Coordinate information
   - Creation/update timestamps

#### Editing Places
1. Click **"Edit"** button on place card
2. Modify any field:
   - Name
   - Address
   - Coordinates
   - Price level
   - Notes
   - Categories (add/remove)
3. Click **"Save Changes"**
4. Card updates immediately

#### Deleting Places
1. Click **"Delete"** button on place card
2. Confirmation prompt appears
3. Confirm deletion
4. ⚠️ **Warning**: Deletes ALL associated dishes permanently
5. Cannot be undone

### Managing Dishes

#### Viewing Dishes
1. Expand a place card
2. **"Dishes"** section shows all dishes for that place
3. Each dish shows name, description, and tags

#### Adding Dishes
1. Within expanded place, click **"Add Dish"**
2. Fill form (see #4-adding-dishes)
3. Save
4. Appears immediately in dish list

#### Editing Dishes
1. Click **"Edit"** button on dish
2. Modify:
   - Name
   - Description
   - Tags (add/remove)
3. Click **"Save Changes"**
4. Updates immediately

#### Deleting Dishes
1. Click **"Delete"** button on dish
2. Confirmation prompt
3. Confirm
4. Removed from place
5. Does NOT delete the place

### Bulk Operations

#### Delete All Dishes in a Place
1. Delete the place (deletes all associated dishes)
2. Or delete dishes one by one

#### Move Dishes Between Places
Currently not supported. Workaround:
1. Note dish details
2. Delete from original place
3. Add to new place manually

### Timestamps
All places and dishes track:
- **Created at**: When first added (Singapore time)
- **Updated at**: When last modified (Singapore time)
- Visible in expanded view or hover tooltip

---

## 12. Export & Import

### What It Does
Backup your entire collection of places, dishes, categories, and tags. Restore from backups or transfer data between devices.

### Export Feature

#### What Gets Exported
- ✅ All places (name, address, coordinates, price, notes, categories)
- ✅ All dishes (name, description, tags, place associations)
- ✅ All custom categories
- ✅ All custom tags
- ✅ Relationships between all entities
- ❌ User credentials (security)
- ❌ Timestamps (regenerated on import)

#### How to Export
1. Click **"⬇ Export Data"** button (usually in settings or menu)
2. Choose format:
   - **JSON** (default, recommended): Complete data with structure
3. Browser downloads file: `eatwhatleh_backup_YYYY-MM-DD.json`
4. Save to secure location

#### When to Export
- **Regular backups**: Weekly or monthly
- **Before bulk changes**: Deleting many places
- **Device changes**: Moving to new phone/computer
- **Data migration**: Switching accounts (future)
- **Peace of mind**: Any time!

### Import Feature

#### What Happens on Import
- Reads JSON file
- Validates data structure
- Creates new records in your account
- **Remaps IDs**: Prevents conflicts with existing data
- **Preserves relationships**: Dishes linked to correct places
- **Adds to existing data**: Does NOT delete current data

#### How to Import
1. Click **"⬆ Import Data"** button
2. Select backup JSON file
3. Review summary:
   - X places to import
   - Y dishes to import
   - Z categories to import
   - W tags to import
4. Click **"Confirm Import"**
5. Wait for processing (usually 2-5 seconds)
6. Success message shows counts
7. Page refreshes with new data

#### Important Notes

⚠️ **Duplicates**: Import does NOT check for duplicates. If you import twice, you'll get duplicate places.

⚠️ **Merging**: To merge with existing data cleanly:
1. Export current data first (safety backup)
2. Import new data
3. Manually remove any duplicates

⚠️ **Categories & Tags**: 
- If imported category/tag name matches existing one, uses existing
- If name doesn't exist, creates new one
- Case-sensitive matching

### File Format (JSON)

```json
{
  "places": [
    {
      "name": "Thai Express",
      "address": "123 Orchard Rd",
      "latitude": 1.3048,
      "longitude": 103.8318,
      "price_level": "medium",
      "notes": "Good pad thai",
      "categories": ["thai"]
    }
  ],
  "dishes": [
    {
      "place_name": "Thai Express",
      "name": "Pad Thai",
      "description": "Classic rice noodles",
      "tags": ["halal", "vegetarian"]
    }
  ],
  "categories": ["thai", "italian", "korean"],
  "tags": ["halal", "vegan", "vegetarian"]
}
```

### Use Cases

#### Scenario 1: Backup Before Updates
1. Export current data
2. Make changes (add/delete places)
3. If mistake, import backup to restore

#### Scenario 2: Share with Friends
1. Export your place list
2. Send JSON file to friend
3. Friend imports into their account
4. Now both have same places (separate accounts)

#### Scenario 3: Multiple Devices
1. Export from Device A
2. Import to Device B
3. Both devices have same data
4. Changes on each device stay separate (no auto-sync)

#### Scenario 4: Starting Fresh
1. Export as backup
2. Manually delete all places
3. Build new list
4. Can import backup later if needed

### Troubleshooting Import

**Import fails with "Invalid file"**:
- Ensure file is JSON format
- Check file wasn't corrupted
- Try exporting fresh backup and re-importing

**Import succeeds but data missing**:
- Check if places have categories/dishes in original
- Verify JSON structure matches example
- Check browser console for errors

**Duplicates after import**:
- Import process doesn't deduplicate
- Manually delete duplicates
- In future, export BEFORE importing

---

## 13. Search Functionality

### What It Does
Quickly find specific places or dishes using text search.

### How to Use

#### Basic Search
1. Locate search bar (usually top of page)
2. Type search query
3. Results filter in real-time
4. Clear search to show all places again

### What Gets Searched

| Field | Searched? | Match Type |
|-------|-----------|------------|
| Place name | ✅ Yes | Partial, case-insensitive |
| Place address | ✅ Yes | Partial, case-insensitive |
| Place notes | ✅ Yes | Partial, case-insensitive |
| Dish names | ✅ Yes | Searches dishes within places |
| Dish descriptions | ✅ Yes | Partial, case-insensitive |
| Categories | ❌ No | Use category filter instead |
| Tags | ❌ No | Use tag filter instead |

### Search Behavior

**Real-time filtering**:
- Results update as you type
- No need to press Enter
- Minimum 1 character to activate

**Partial matches**:
- "thai" finds "Thai Express"
- "pad" finds places with "Pad Thai" dish
- "orchard" finds places on "Orchard Road"

**Case-insensitive**:
- "THAI" = "thai" = "Thai"
- No need to worry about capitalization

### Combining Search with Filters

**Search + Filters work together**:
1. Enter search term: "thai"
2. Select filters: Halal + Near
3. Results show: Places matching "thai" AND having halal dishes AND nearby

This is powerful for specific queries:
- Search "pizza" + Low price = Budget pizza places
- Search "orchard" + High price = Fine dining on Orchard Road
- Search "noodle" + Vegetarian tag = Vegetarian noodle options

### Search Tips

**Finding a specific place**:
- Type distinctive part of name: "express", "court"
- Check address if multiple matches

**Finding dish types**:
- Search dish name: "burger", "sushi", "curry"
- Shows all places serving that dish

**Location-based search**:
- Search street name: "orchard", "bugis"
- Search area: "airport", "downtown"

**Memory aids**:
- Search notes: If you wrote "best coffee" in notes, search "coffee"

### Search Results

**Place cards show**:
- Highlighted match (bold or underlined)
- Full place details
- Can still expand for dishes
- Edit/Delete still functional

**No results**:
- "No places found" message
- Check spelling
- Try shorter search term
- Clear filters that might be too restrictive

### Advanced: Search + Random Picker

Workflow for finding specific type randomly:
1. Search "japanese"
2. Apply filters (e.g., Near + Medium price)
3. Click "Pick for Me!"
4. Random selection from Japanese places matching filters

This narrows down categories without scrolling through full list.

---

## 14. Dark Mode

### What It Does
Automatically adapts interface colors based on your system preferences for comfortable viewing in low-light conditions.

### How It Works

**Automatic Detection**:
- Reads your operating system's dark mode setting
- Switches automatically when you toggle system dark mode
- No manual toggle needed in app

**What Changes**:
- Background: White → Dark gray/black
- Text: Black → White/light gray
- Cards: White → Dark gray with borders
- Badges: Adjusted colors for visibility
- Buttons: Inverted colors
- Forms: Dark backgrounds with light text
- Shadows: Subtle glows instead of shadows

### Enabling System Dark Mode

**Windows 10/11**:
1. Settings → Personalization → Colors
2. Choose "Dark" under "Choose your mode"

**macOS**:
1. System Preferences → General
2. Appearance → Dark

**iOS**:
1. Settings → Display & Brightness
2. Select "Dark"

**Android**:
1. Settings → Display
2. Dark theme → On

**Linux** (varies by distro):
- Usually in System Settings → Appearance

### Browser Dark Mode
If your OS doesn't have dark mode:
- Some browsers (Chrome, Firefox) have force dark mode extensions
- Or set OS to dark specifically for work hours

### Color Accessibility

**Dark mode preserves**:
- Category color distinctions
- Tag color coding
- Price level indicators
- Distance visual hierarchy

**Adjustments for readability**:
- Category badges: Darker backgrounds, brighter text
- Tag badges: Adjusted saturation
- Links: Higher contrast blue
- Borders: Visible in both modes

### Tips for Best Experience

**Use system scheduling**:
- Auto-switch dark mode at sunset (most OS support this)
- App follows automatically
- No need to toggle manually

**Check in both modes**:
- If you're adding custom categories/tags
- Pick colors that work in both light and dark
- Test visibility before saving

**Devices with OLED screens**:
- Dark mode saves battery
- True black backgrounds (not just dark gray)
- Easier on eyes in dark environments

---

## 15. Tips & Best Practices

### Getting Started

#### First-Time Setup
1. **Add 5-10 favorite places** you visit regularly
2. **Assign accurate categories** (helps filtering)
3. **Add dishes with tags** for dietary needs
4. **Enable location permission** for distance features
5. **Try the random picker** with and without filters

#### Building Your Place List
- **Start local**: Add places within 5km first
- **Use Google Maps integration**: Quick way to populate list
- **Add notes generously**: "Cash only", "Long queue during lunch"
- **Include variety**: Different cuisines, prices, distances

### Using the Random Picker Effectively

#### For Solo Decisions
- Use price filter to stay within budget
- Use distance filter based on time available
- No other filters = maximum variety

#### For Group Decisions
- **Everyone picks one filter**: Fair and democratic
  - Person A: Category (Thai)
  - Person B: Tag (Vegetarian)
  - Person C: Distance (Near)
  - Person D: Price (Medium)
- **Apply all** and let randomness decide
- Reduces decision fatigue

#### For Dietary Restrictions
1. Each person with restrictions picks their tag
2. Apply multiple tags if group has multiple needs
3. Random picker ensures everyone can eat

#### Exploring New Places
- Filter by unfamiliar categories
- Use "Far" distance to discover new areas
- Combine with Google Maps search for recent additions

### Data Management

#### Regular Maintenance
- **Monthly**: Remove closed places
- **Quarterly**: Update prices if changed
- **Yearly**: Export backup for archival

#### Organizing Places
- Use clear, full names: "Thai Express (Orchard)" vs "TE"
- Add area to notes: "Near MRT station"
- Keep coordinates updated for accuracy

#### Organizing Dishes
- Be specific: "Fried Rice" → "Pineapple Fried Rice"
- Note spice levels in description: "Very spicy!"
- Tag generously: Better over-tagged than under-tagged

#### Custom Categories
**Good category examples**:
- By cuisine: "Chinese", "Indian", "Malay"
- By occasion: "Quick Lunch", "Date Night", "Family Dinner"
- By location: "Near Office", "Near Home", "Airport Area"

**Avoid**:
- Overly specific: "Thai Noodles Only"
- Duplicates: "Thai" and "Thai Food"

#### Custom Tags
**Good tag examples**:
- "Dairy-Free", "Gluten-Free", "Nut-Free"
- "Low-Carb", "High-Protein"
- "Spicy", "Mild"

**Avoid**:
- Redundant: "Vegan" + "Plant-Based" (pick one)
- Too broad: "Good" (all dishes should be good!)

### Performance Tips

#### Faster Load Times
- Limit to 50-100 places (database stays responsive)
- Delete old/closed places regularly
- Archive rarely-used places (export, then delete)

#### Efficient Filtering
- Start with restrictive filters (fewer results)
- Add broader filters only if needed
- Clear filters between random picks for variety

### Privacy & Security

#### Location Privacy
- App only uses location during active session
- Not stored permanently
- Can deny permission and manually use distance filter based on notes

#### Data Privacy
- Your places are private to your account
- No sharing with other users
- Export sensitive places (home address cafes) separately

#### Secure Backups
- Store export files securely
- Don't share exports publicly (may contain personal info)
- Encrypt backup files if containing sensitive notes

### Mobile Usage

#### Why Mobile-First?
EatWhatLeh is **designed primarily for mobile browsers** because:
- Real-world decisions happen when you're out with friends
- GPS location is most accurate on mobile devices
- Touch interface is faster for quick filtering
- Instant decision-making on the spot

#### Mobile Browser Optimization
✅ **Touch-optimized interface**:
- Large buttons and tap targets (44x44px minimum)
- Swipe-friendly cards
- No hover-dependent interactions
- Optimized for one-handed use

✅ **Performance optimizations**:
- Fast load times on 4G/5G
- Minimal data usage
- Responsive images
- Efficient filtering algorithms

✅ **Mobile-specific features**:
- GPS-based distance calculation
- Add to home screen (PWA-like behavior)
- Works in any mobile browser (no app store needed)
- Portrait and landscape support

#### Mobile Browser Tips
- **iOS Safari**: Add to home screen via Share → Add to Home Screen
- **Android Chrome**: Look for "Add to Home Screen" prompt
- **Location permission**: More accurate than desktop
- **Use smaller search radius**: 1-2km works best on mobile
- **Tap to expand**: Place cards expand with single tap
- **Filter shortcuts**: Quick access to dietary filters

#### On-the-Go Workflow
1. Open app on your phone (or from home screen icon)
2. Grant location permission when you arrive at lunch area
3. Apply distance filter: "Near" (uses GPS)
4. Apply any dietary/price filters
5. Hit "Pick for Me!" immediately
6. Navigate using address shown (tap to open in maps app)

#### Mobile Browser Compatibility
- **iOS Safari 14+**: Full support including WebAuthn
- **Chrome Mobile**: Full support, recommended
- **Firefox Mobile**: Full support
- **Samsung Internet**: Full support
- **Edge Mobile**: Full support
- **Opera Mobile**: Compatible

---

## 16. Troubleshooting

### Authentication Issues

#### Can't Register
**Symptoms**: Registration fails, no passkey prompt

**Solutions**:
- Ensure browser supports WebAuthn (Chrome 90+, Firefox 88+, Safari 14+)
- Check if device has biometric authentication or security key
- Try different browser
- Clear browser cache and cookies
- Ensure username is unique (not already taken)

#### Can't Login
**Symptoms**: Can't authenticate with existing passkey

**Solutions**:
- Use same device/browser where you registered
- Check if passkey syncing is enabled (iCloud Keychain, Google Password Manager)
- Try registering a new authenticator on current device
- Contact administrator if account locked

#### Session Expires
**Symptoms**: Logged out unexpectedly

**Solutions**:
- Sessions expire after 7 days (security)
- Simply log back in
- Avoid using app on public/shared computers

### Random Picker Issues

#### "No places match your filters"
**Symptoms**: Can't pick, 0 results

**Solutions**:
- **Check category filter**: Maybe no places in selected cuisines
- **Check tag filter**: Maybe no dishes with dietary tags in those places
- **Check distance filter**: Places might not have coordinates, or all are outside range
- **Check price filter**: Maybe no places at selected price levels
- **Solution**: Uncheck some filters, or add more places matching criteria

#### Same place keeps getting picked
**Symptoms**: Random picker not seeming random

**Solutions**:
- If only 2-3 places match filters, statistically normal
- Add more places to increase variety
- Broaden filters slightly
- Check if other places have correct categories/tags assigned

#### Random picker doesn't respect filters
**Symptoms**: Picked place doesn't match selected filters

**Solutions**:
- **Report bug**: This shouldn't happen
- Check browser console for errors
- Try refreshing page and clearing filters
- Re-apply filters one at a time

### Distance Calculation Issues

#### "Allow location permission" keeps showing
**Symptoms**: Can't enable location

**Solutions**:
- **Browser settings**: Check if location permission blocked for site
  - Chrome: Click lock icon in address bar → Site settings → Location → Allow
  - Firefox: Click lock icon → Permissions → Location → Allow
  - Safari: Safari menu → Preferences → Websites → Location
- **System settings**: Check if browser has OS-level location permission
- **HTTPS required**: Location API requires secure connection

#### Distances seem wrong
**Symptoms**: Shows "5km" but place is across the street

**Solutions**:
- Check place coordinates (lat/lng) are correct
- Coordinates might be swapped (lat ↔ lng)
- Re-add coordinates from Google Maps
- Use Google Maps integration to auto-populate

#### No distances showing
**Symptoms**: Place cards don't show distance

**Solutions**:
- Places missing latitude/longitude → Add coordinates
- Location permission not granted → Allow in browser
- GPS not available → Check device settings

### Google Maps Integration Issues

#### "Search failed"
**Symptoms**: Google Maps search returns error

**Solutions**:
- **API key issue**: Contact administrator (GOOGLE_MAPS_API_KEY not set)
- **Quota exceeded**: Used up daily request limit, try again tomorrow
- **Network error**: Check internet connection
- **Invalid location**: Grant location permission

#### No results from search
**Symptoms**: Search completes but 0 results

**Solutions**:
- Increase search radius (1km → 5km)
- Remove keyword filter (search more broadly)
- Remove "Open now" filter
- Change location (maybe nothing nearby)

#### Can't add place from Google results
**Symptoms**: "Add This Place" doesn't work

**Solutions**:
- Check browser console for errors
- Try refreshing page
- Manually copy details and use "Add New Place" form
- Report bug if persistent

### Import/Export Issues

#### Export file is empty OR Export not downloading
**Symptoms**: File downloads but has no data OR doesn't download

**Solutions**:
- Check if you have places added (need data to export)
- Try different browser
- Check browser download settings
- Disable popup blockers temporarily

#### Import fails with error
**Symptoms**: "Invalid file" or "Import failed"

**Solutions**:
- Ensure file is JSON format (ends in `.json`)
- Don't edit export file manually (breaks structure)
- File might be corrupted during transfer → Re-export
- Check file isn't empty (minimum `{}` content)

#### Data missing after import
**Symptoms**: Import succeeds but places not showing

**Solutions**:
- Refresh page (sometimes needed)
- Check if import count matched expected (e.g., "10 places imported")
- Check search/filters aren't hiding imported places
- Verify JSON file contains data before importing

### Performance Issues

#### App loading slowly
**Symptoms**: Takes long time to show places

**Solutions**:
- Check internet connection
- Clear browser cache
- Reduce number of saved places (aim for <100)
- Close other browser tabs using memory
- Try different browser

#### Search is laggy
**Symptoms**: Typing in search is delayed

**Solutions**:
- Too many places (>200) → Delete unused ones
- Clear search field when not using
- Restart browser
- Update browser to latest version

### Display Issues

#### Broken layout
**Symptoms**: Cards overlapping, text cut off

**Solutions**:
- Zoom level too high/low → Reset to 100% (Ctrl/Cmd + 0)
- Browser window too small → Resize or use mobile responsive design
- Clear browser cache
- Try different browser

#### Colors look wrong
**Symptoms**: Category/tag colors don't match descriptions

**Solutions**:
- Check if dark mode enabled (colors adapt automatically)
- Browser extension interfering (disable extensions)
- Color blind mode in OS (affects website colors)

#### Styles not loading
**Symptoms**: No colors, plain text only

**Solutions**:
- CSS not loading → Refresh with Ctrl+F5 (hard refresh)
- Network error → Check internet connection
- Browser cache issue → Clear cache
- Ad blocker interfering → Whitelist site

### Data Issues

#### Lost all data
**Symptoms**: All places disappeared

**Solutions**:
- **Check if logged into correct account** (most common mistake!)
- Different device = different data (no auto-sync)
- Accidentally deleted → Restore from export if you have backup
- Database corruption → Contact administrator (rare)

#### Duplicate places after import
**Symptoms**: Same place listed multiple times

**Solutions**:
- Expected behavior (import doesn't deduplicate)
- Manually delete duplicates
- In future: Export before importing

#### Can't delete place/dish
**Symptoms**: Delete button doesn't work

**Solutions**:
- Confirmation dialog might be hidden → Check for popups
- Browser console shows error → Report bug
- Try refreshing page first
- Try different browser

### Browser Compatibility

#### Mobile Browsers (Primary Target)
| Browser | Status | Notes |
|---------|--------|-------|
| **iOS Safari 14+** | ✅ **Fully supported** | **Primary platform**, requires iOS 14+ for WebAuthn |
| **Chrome Mobile** | ✅ **Fully supported** | **Recommended on Android** |
| **Firefox Mobile** | ✅ Fully supported | Android and iOS |
| **Samsung Internet** | ✅ Fully supported | Android default on Samsung devices |
| **Edge Mobile** | ✅ Fully supported | Chromium-based |
| **Opera Mobile** | ✅ Compatible | Full feature support |

#### Desktop Browsers (Also Supported)
| Browser | Status | Notes |
|---------|--------|-------|
| Chrome 90+ | ✅ Fully supported | Desktop fallback |
| Firefox 88+ | ✅ Fully supported | Desktop fallback |
| Safari 14+ | ✅ Fully supported | macOS 11+ for WebAuthn |
| Edge 90+ | ✅ Fully supported | Chromium-based |
| Internet Explorer | ❌ Not supported | Use modern browser |

**Note**: This app is **optimized for mobile browsers** as the primary use case involves making meal decisions on-the-go with GPS location.

### Getting Help

If none of these solutions work:

1. **Check browser console**:
   - Press F12 → Console tab
   - Look for red error messages
   - Screenshot errors for reporting

2. **Try incognito/private mode**:
   - Rules out extension interference
   - Fresh session without cache

3. **Collect details**:
   - Browser name and version
   - Operating system
   - Steps to reproduce issue
   - Screenshot of problem

4. **Contact administrator**:
   - Provide details above
   - Include browser console errors
   - Describe expected vs actual behavior

---

## Feature Checklist

What's implemented in EatWhatLeh:

- [x] **WebAuthn Authentication**: Passwordless login
- [x] **Place Management**: Add, edit, delete eating places
- [x] **Dish Management**: Add menu items to places
- [x] **Category System**: Customizable cuisine/type categories
- [x] **Tag System**: Customizable dietary tags
- [x] **Random Picker**: Core decision-making feature
- [x] **Multi-Filter Support**: Category, tag, distance, price
- [x] **Distance Calculation**: Real-time GPS-based distance
- [x] **Price Levels**: Low/Medium/High budget filtering
- [x] **Google Maps API**: Search and import nearby places
- [x] **Export/Import**: JSON backup and restore
- [x] **Search**: Real-time text search
- [x] **Dark Mode**: Automatic system preference detection
- [x] **Singapore Timezone**: Consistent time handling
- [x] **User Isolation**: Private data per account
- [x] **Mobile-First Responsive Design**: Optimized for mobile browsers, supports desktop
- [x] **Touch-Optimized UI**: Large tap targets, swipe-friendly cards
- [x] **GPS Integration**: Mobile device location for distance filtering

---

## Version Information

**App Name**: EatWhatLeh
**Purpose**: Group meal decision randomizer (mobile-first)
**Design Philosophy**: Mobile browser optimized for on-the-go decisions
**Version**: 1.0
**Last Updated**: February 2026
**Primary Platform**: Mobile browsers (iOS Safari, Chrome Mobile)
**Also Compatible**: Desktop browsers (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)
**Timezone**: Asia/Singapore (SGT, UTC+8)
**Responsive**: Fully responsive across all screen sizes (320px - 4K)

---

## Support & Feedback

For issues, questions, or feature requests:
1. Check this user guide first
2. Review troubleshooting section (#16)
3. Check browser console for errors (F12)
4. Try different browser
5. Contact app administrator with:
   - Browser and version
   - Steps to reproduce issue
   - Screenshots
   - Console errors

### Future Features (Potential)
- Place ratings (personal)
- Visit history tracking
- Favorite places marking
- Group voting mode
- Place recommendations based on history
- Opening hours tracking
- Photo uploads for dishes
- Review/notes from group members
- Mobile app version

---

**End of User Guide**

This guide covers all currently implemented features in EatWhatLeh app. Use it as a reference to make the most of the random meal picker when your group asks "What should we eat?" 🍽️