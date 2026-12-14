# Smoke & Spice

A static restaurant menu and dashboard for Smoke & Spice, a tandoor, biryani, and charcoal grill restaurant.

## Features

- Dashboard with current offers, popular dishes, category browsing, and menu search
- Full menu organized into 19 vegetarian, non-vegetarian, and extras categories
- Vegetarian and non-vegetarian dietary filters
- Category tabs with scroll tracking
- Menu and dashboard search with direct links to dishes
- Offer links that filter the menu to selected items
- Responsive layout for desktop and mobile
- Prices displayed in INR

## Preview locally

This project has no build dependencies. From the workspace root, start a local server:

```bash
cd smoke-spice
python3 -m http.server 8080
```

Open `http://localhost:8080/index.html` in your browser.

## Project structure

- `smoke-spice/index.html` - Dashboard page
- `smoke-spice/menu.html` - Full menu page
- `smoke-spice/dashboard.js` - Dashboard rendering and dashboard search
- `smoke-spice/menu.js` - Menu filtering, tabs, search, and category navigation
- `smoke-spice/data.js` - Menu categories, dishes, prices, popular items, and offers
- `smoke-spice/menu-categories.json` - Menu category seed and UI metadata
- `smoke-spice/styles.css` - Shared styles for both pages

## Updating the menu

Menu content is maintained in `smoke-spice/data.js`.

A dish uses the `dish()` helper and may include a price, size variants, dietary type, description, popularity, comparison price, or serving information:

```js
dish("vm19", "Paneer Butter Masala", "veg", 220);
```

To add or update a dish:

1. Find the relevant category in `MENU.categories`.
2. Add or edit a `dish()` entry in its `items` array.
3. Give each dish a unique `id`.
4. Refresh the page to see the change.

Menu category names and order should remain consistent with `smoke-spice/menu-categories.json`. The JSON file also documents the intended filter and tab behavior.
