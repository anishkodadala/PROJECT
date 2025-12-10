# E-Commerce Store

A modern e-commerce application with cart and checkout functionality built with React, TypeScript, and Tailwind CSS.

## Features

- **Product Catalog**: Browse through a collection of products with images, descriptions, and pricing
- **Shopping Cart**: 
  - Add/remove items
  - Update quantities
  - Real-time subtotal calculation
  - Persistent cart state via localStorage
  - Cart drawer with item count badge
- **Checkout Flow**:
  - Customer information form with validation
  - Shipping address form
  - Shipping method selection
  - Order summary with totals
  - Ready for backend API integration
- **Responsive Design**: Mobile-friendly interface that works on all screen sizes

## Tech Stack

- **React 18** with TypeScript
- **React Router** for navigation
- **Context API + useReducer** for state management
- **Tailwind CSS** for styling
- **Vite** for fast development and building
- **localStorage** for cart persistence

## Getting Started

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

The application will be available at `http://localhost:5173`

### Build

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── Header.tsx      # Navigation header with cart icon
│   ├── CartDrawer.tsx  # Sliding cart drawer
│   └── ProductCard.tsx # Product display card
├── context/
│   └── CartContext.tsx # Cart state management
├── data/
│   └── products.ts     # Mock product data
├── pages/
│   ├── ProductsPage.tsx   # Product catalog page
│   └── CheckoutPage.tsx   # Checkout form page
├── types/
│   └── index.ts        # TypeScript interfaces
├── App.tsx             # Main application component
├── main.tsx            # Application entry point
└── index.css           # Global styles
```

## Cart State Management

The cart uses React Context API with useReducer for predictable state management:

- **ADD_TO_CART**: Add a product or increment quantity if already in cart
- **REMOVE_FROM_CART**: Remove an item completely
- **UPDATE_QUANTITY**: Change item quantity (removes if quantity becomes 0)
- **CLEAR_CART**: Empty the entire cart
- **LOAD_CART**: Restore cart from localStorage on app load

Cart state is automatically persisted to localStorage on every change.

## API Integration

The checkout form includes a placeholder submit handler. To integrate with a backend:

1. Replace the mock submit handler in `CheckoutPage.tsx`
2. Add your API endpoint
3. Handle loading, success, and error states
4. Implement payment processing integration

## Future Enhancements

- User authentication
- Product search and filtering
- Product detail pages
- Order history
- Payment gateway integration
- Backend API integration
