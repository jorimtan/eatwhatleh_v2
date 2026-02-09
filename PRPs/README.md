# Product Requirement Prompts (PRPs) - Index

This directory contains detailed Product Requirement Prompts split by feature for the **EatWhatLeh** meal finder app. Each PRP provides comprehensive guidance for implementing a specific feature using AI coding assistants.

## 📋 PRP Files

### Core Features

1. **[01-places-crud.md](01-places-crud.md)** - Places CRUD Operations
   - Create, read, update, delete eating places
   - Name, address, coordinates, price levels, notes
   - Singapore timezone handling
   - Validation rules and error handling
   - Multi-category assignment

2. **[02-categories-management.md](02-categories-management.md)** - Categories Management
   - Customizable cuisine types (Thai, Italian, Korean, Japanese, etc.)
   - Color-coded badges
   - User-specific category lists
   - Category assignment to places
   - Many-to-many relationships

3. **[03-dishes-crud.md](03-dishes-crud.md)** - Dishes CRUD Operations
   - Add menu items to places
   - Dish names, descriptions
   - Tag assignment for dietary preferences
   - Place-dish one-to-many relationships
   - Cascade delete behavior

4. **[04-tags-management.md](04-tags-management.md)** - Tags Management
   - Customizable dietary tags (Halal, Vegan, Vegetarian, etc.)
   - Color-coded labels
   - User-specific tag lists
   - Tag assignment to dishes
   - Many-to-many relationships

5. **[05-random-picker.md](05-random-picker.md)** - Random Picker (Core Feature)
   - Main app purpose: random meal decision maker
   - Filter-based selection algorithm
   - Combined filter logic (AND behavior)
   - Visual results display
   - Group decision use cases

### Advanced Features

6. **[06-filtering-system.md](06-filtering-system.md)** - Filtering System
   - Category filter (cuisine types, OR logic)
   - Tag filter (dietary needs, dish-level, OR logic)
   - Distance filter (near/medium/far)
   - Price filter (low/medium/high)
   - Combined filters with AND logic
   - Real-time filter counters

7. **[07-distance-calculation.md](07-distance-calculation.md)** - Distance Calculation
   - GPS-based location from browser
   - Haversine formula for accuracy
   - Distance categories (near <2km, medium 2-5km, far >5km)
   - Privacy-first (no location storage)
   - Coordinate requirements for places
   - Visual distance badges

8. **[08-price-levels.md](08-price-levels.md)** - Price Levels Management
   - Three-level system (Low/Medium/High)
   - User-customizable thresholds
   - Visual indicators (💰 symbols)
   - Price-based filtering
   - Budget planning support

9. **[09-google-maps-integration.md](09-google-maps-integration.md)** - Google Maps Integration
   - Places API nearby search
   - Configurable radius (1km/2km/5km)
   - Auto-populate place data
   - Coordinate extraction
   - Search filters (cuisine, rating, open now)
   - Privacy considerations

### Data Management

10. **[10-export-import.md](10-export-import.md)** - Export & Import
    - JSON-based backup/restore
    - ID remapping on import
    - Relationship preservation (places→dishes, categories, tags)
    - Data validation
    - User isolation

11. **[11-search-functionality.md](11-search-functionality.md)** - Search Functionality
    - Real-time place name search
    - Address and notes search
    - Client-side performance
    - Case-insensitive matching
    - Integration with filtering

### Mobile & UI

12. **[12-mobile-optimization.md](12-mobile-optimization.md)** - Mobile-First Design
    - Touch target sizing (44x44px minimum)
    - Responsive layouts (320px-4K)
    - Mobile browser optimizations
    - Geolocation integration
    - Performance targets (<3s load on 4G)
    - iOS Safari and Chrome Mobile compatibility

### Infrastructure

13. **[13-authentication-webauthn.md](13-authentication-webauthn.md)** - WebAuthn/Passkeys Authentication
    - Passwordless authentication flow
    - Registration and login with biometrics
    - Session management with JWT (7-day expiry)
    - Route protection via proxy.ts (Next.js 16)
    - User data isolation

## 🎯 How to Use These PRPs

### For AI Coding Assistants (GitHub Copilot, etc.)

1. **Feature Implementation**: Copy the entire PRP into your chat to implement a feature from scratch
2. **Bug Fixes**: Reference specific sections when debugging issues
3. **Code Review**: Use acceptance criteria to validate implementations
4. **Testing**: Use test case sections to generate E2E and unit tests

### For Developers

1. **Architecture Understanding**: Read PRPs to understand design decisions
2. **API Contracts**: Reference for endpoint specifications
3. **Edge Cases**: Comprehensive coverage of edge cases and error handling
4. **Best Practices**: Each PRP includes project-specific patterns

## 📚 PRP Structure

Each PRP follows this consistent structure:

- **Feature Overview** - High-level description
- **User Stories** - User personas and their needs
- **User Flow** - Step-by-step interaction patterns
- **Technical Requirements** - Database schema, API endpoints, types
- **UI Components** - React component examples
- **Edge Cases** - Unusual scenarios and handling
- **Acceptance Criteria** - Testable requirements
- **Testing Requirements** - E2E and unit test specifications
- **Out of Scope** - Explicitly excluded features
- **Success Metrics** - Measurable outcomes

## 🔗 Related Documentation

- **[.github/copilot-instructions.md](../.github/copilot-instructions.md)** - AI agent instructions for the entire codebase
- **[USER_GUIDE.md](../USER_GUIDE.md)** - Comprehensive 2000+ line user documentation
- **[README.md](../README.md)** - Setup and installation guide

## 🚀 Development Workflow

### Implementing a New Feature

1. Read the corresponding PRP file thoroughly
2. Reference `.github/copilot-instructions.md` for project patterns
3. Check `USER_GUIDE.md` for user-facing behavior
4. Implement following the technical requirements
5. Validate against acceptance criteria
6. Write tests based on testing requirements section

### Using with GitHub Copilot Chat

```plaintext
"I want to implement [feature name]. 
Here's the PRP: [paste PRP content]
Please help me implement this following the project patterns."
```

### Feature Dependencies

Some features depend on others being implemented first:

```
Places CRUD (01) → Categories (02), Dishes (03)
Tags Management (04) → Dishes (03)
Places (01) + Dishes (03) → Random Picker (05)
Categories (02) + Tags (04) → Filtering System (06)
Places with Coordinates (01) → Distance Calculation (07)
Places (01) → Price Levels (08), Google Maps (09)
Places (01) + Dishes (03) + Categories (02) + Tags (04) → Export/Import (10)
Places (01) → Search (11)
Mobile Optimization (12) → All UI features
Authentication (13) → All features (require session for production, but can be added last)
```

## 📊 Implementation Priority

Recommended implementation order:

1. **Phase 1 - Foundation**
   - 01: Places CRUD
   - 02: Categories Management
   - 03: Dishes CRUD
   - 04: Tags Management

2. **Phase 2 - Core Feature**
   - 05: Random Picker (main app purpose)
   - 06: Filtering System

3. **Phase 3 - Location Services**
   - 07: Distance Calculation
   - 08: Price Levels
   - 09: Google Maps Integration

4. **Phase 4 - Data Management**
   - 10: Export & Import
   - 11: Search Functionality

5. **Phase 5 - Polish & Infrastructure**
   - 12: Mobile Optimization (should be considered throughout)
   - 13: Authentication (WebAuthn)

## 🛠️ Technical Stack Reference

All PRPs assume:
- **Framework**: Next.js 16 (App Router)
- **Database**: SQLite via better-sqlite3
- **Auth**: WebAuthn via @simplewebauthn
- **Timezone**: Singapore (Asia/Singapore) throughout
- **Testing**: Playwright for E2E tests
- **Styling**: Tailwind CSS 4

## 💡 Tips for AI Assistants

1. **Always reference `.github/copilot-instructions.md`** first for project-wide patterns
2. **Use Singapore timezone functions** from `lib/timezone.ts` for all date/time operations
3. **Follow API route patterns** with async params in Next.js 16
4. **Database operations are synchronous** (better-sqlite3, no async/await)
5. **Client components** in `app/page.tsx` handle UI, API routes handle DB
6. **Mobile-first design** - prioritize touch targets (44x44px) and responsive layouts
7. **Random picker is core feature** - all filtering logic serves this purpose
8. **Geolocation privacy** - never store user location permanently
9. **WebAuthn counter handling** - always use `?? 0` for undefined counter values
10. **Many-to-many relationships** - places↔categories and dishes↔tags via junction tables

## 📝 Contributing

When adding new PRPs:
1. Follow the established structure
2. Include all required sections
3. Provide specific code examples
4. Document edge cases thoroughly
5. Update this index file

---

**Last Updated**: February 9, 2026
**Total PRPs**: 13
**Total Features Documented**: 12 core application features + 1 infrastructure feature
