# QuickBite Food Delivery API Screenshots

This repository contains documentation screenshots from the QuickBite Food Delivery FastAPI application.

## Project Overview

QuickBite is a complete FastAPI food delivery system with 20 API endpoints. This repository documents the API's Swagger UI documentation and key endpoints.

**API URL:** https://sturdy-waddle-7vw76r9pj6qw2r4g-8000.app.github.dev/docs

## Screenshots

### 1. Swagger UI - API Documentation Home
Showing the QuickBite Food Delivery API title, version (1.0.0), and the beginning of the API endpoints list with the 'default' section expanded.

**Key Features Visible:**
- API Title: "QuickBite Food Delivery" (Version 1.0.0)
- Description: "Complete FastAPI Food Delivery System with 20 Endpoints"
- Menu Endpoints Section:
  - GET / (Root endpoint)
  - GET /menu/summary (Menu Summary)
  - GET /menu/filter (Filter Menu)
  - GET /menu/search (Search Menu)
  - GET /menu/sort (Sort Menu)
  - GET /menu/page (Paginate Menu)
  - GET /menu/browse (Browse Menu)
  - GET /menu (Get Menu)
  - GET /menu/{item_id} (Get Menu Item)

### 2. API Response Examples
Showing the /menu endpoint response structure with parameters, responses, and media type (application/json) configuration.

**Key Features Visible:**
- Parameters Section: "No parameters"
- Responses Section with HTTP Status Code 200
- "Successful Response" status
- Media Type: application/json
- Response configuration with Accept header controls
- Example Value and Schema tabs for viewing response format

### 3. Cart and Order Operations
Showing the remaining API endpoints including cart operations (add to cart, get cart, remove item, checkout), order endpoints, and the data schemas section.

**Key Features Visible:**
- Order Endpoints:
  - POST /orders (Create Order)
  - GET /orders/search (Search Orders)
- Cart Endpoints:
  - POST /cart/add (Add To Cart)
  - GET /cart (Get Cart)
  - DELETE /cart/{item_id} (Remove From Cart)
  - POST /cart/checkout (Checkout Cart)
- Data Schemas:
  - CheckoutRequest
  - HTTPValidationError
  - OrderRequest
  - ValidationError

## API Endpoints Summary

### Menu Endpoints (9 total)
- `GET /` - Root endpoint
- `GET /menu/summary` - Get menu summary
- `GET /menu/filter` - Filter menu items
- `GET /menu/search` - Search menu items
- `GET /menu/sort` - Sort menu items
- `GET /menu/page` - Paginate menu items
- `GET /menu/browse` - Browse menu
- `GET /menu` - Get full menu
- `GET /menu/{item_id}` - Get specific menu item

### Order Endpoints (3 total)
- `GET /orders` - Get all orders
- `POST /orders` - Create new order
- `GET /orders/search` - Search orders

### Cart Endpoints (4 total)
- `POST /cart/add` - Add item to cart
- `GET /cart` - Get cart contents
- `DELETE /cart/{item_id}` - Remove item from cart
- `POST /cart/checkout` - Checkout cart

## Response Format

All API endpoints return JSON responses with appropriate HTTP status codes:
- **200** - Success
- **4xx** - Client errors
- **5xx** - Server errors

## Technology Stack

- **Framework:** FastAPI
- **API Documentation:** Swagger UI (OpenAPI 3.1)
- **Language:** Python

## Created On

March 22, 2026
