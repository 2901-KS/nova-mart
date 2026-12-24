# NOVA MART
### Thoughtful Finds for Modern Living

A modern, responsive e-commerce storefront built to deliver a smooth and intuitive online shopping experience. NOVA MART brings together thoughtfully curated products, clean visual design, and interactive shopping functionality in a lightweight frontend application.

**Live Website:** [https://nova-mart-gold.vercel.app/](https://nova-mart-gold.vercel.app/)

---

## Overview

NOVA MART is a frontend e-commerce platform designed around simplicity, accessibility, and usability. The interface features a contemporary retail aesthetic with a warm neutral colour palette, deep navy typography, and vibrant accent colours.

The project focuses on building an engaging shopping experience with interactive product discovery, dynamic cart management, and responsive layouts across different screen sizes.

## Features

### Modern Homepage
- Clean and responsive navigation interface.
- Promotional announcement bar.
- Featured hero banner with shopping call-to-action.
- Curated product collections and promotional sections.
- Dedicated best-selling and trending product sections.

### Product Discovery
- Product search functionality.
- Category-based product filtering.
- Product cards with images and descriptions.
- Product pricing, ratings, and discount information.
- Organised product collections for easier browsing.

### Interactive Shopping Cart
- Add products to the shopping cart.
- Real-time cart item count.
- Increase or decrease product quantities.
- Remove individual products.
- Clear the entire cart.
- Automatic subtotal calculation.
- Persistent cart data using browser LocalStorage.
- Dedicated shopping cart drawer with empty and populated states.

### Responsive Design
- Mobile-friendly navigation.
- Responsive product grids.
- Adaptive layouts for desktop, tablet, and mobile.
- Touch-friendly interactive elements.

### Additional Features
- Newsletter email input with validation.
- Interactive account interface.
- Demo checkout interaction.
- Customer support and informational footer sections.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and semantic markup |
| CSS3 | Styling and responsive presentation |
| Tailwind CSS | Utility-first styling |
| JavaScript (ES6+) | Interactive functionality and DOM manipulation |
| LocalStorage API | Persistent shopping cart data |
| Material Symbols | Interface icons |
| Vercel | Website hosting and deployment |

## Project Structure

```text
nova-mart/
│
├── index.html          # Main application and interface
│
├── images/
│   ├── image_1.png
│   ├── image_2.png
│   ├── image_3.png
│   ├── image_4.png
│   ├── image_5.png
│   └── image_6.png
│
└── README.md           # Project documentation
```

## Getting Started

### Prerequisites

- A modern web browser.
- Internet connection for externally loaded styling and icon resources.
- Optional: Visual Studio Code and Live Server extension.

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/nova-mart.git
```

**2. Navigate to the project directory**

```bash
cd nova-mart
```

**3. Run the application**

Open `index.html` directly in your browser.

Alternatively, use VS Code Live Server or run:

```bash
python -m http.server 5500
```

Visit:

```text
http://localhost:5500
```

## Shopping Cart Implementation

The shopping cart is implemented entirely on the frontend using JavaScript.

Cart operations are handled dynamically without requiring a backend server.

The application uses browser LocalStorage to retain cart information between page refreshes.

The cart supports:

- Adding new products.
- Updating existing product quantities.
- Removing products.
- Recalculating the subtotal.
- Restoring saved cart information when the application is reopened.

This provides a functional shopping experience while keeping the application lightweight.

## Deployment

The application is hosted on Vercel.

**Live Deployment:** [https://nova-mart-gold.vercel.app/](https://nova-mart-gold.vercel.app/)

To deploy your own version:

1. Push the project to a GitHub repository.
2. Import the repository into Vercel.
3. Select the appropriate project configuration for a static website.
4. Deploy the application.
5. Access the generated public URL.

## Testing

The following functionalities have been tested:

- [x] Homepage rendering and navigation.
- [x] Product discovery and category filtering.
- [x] Product search.
- [x] Adding products to cart.
- [x] Cart item count updates.
- [x] Quantity increment and decrement.
- [x] Removing individual products.
- [x] Clearing the shopping cart.
- [x] Automatic subtotal calculation.
- [x] Cart persistence after page refresh.
- [x] Empty cart state.
- [x] Responsive interface.

## Future Improvements

Potential enhancements include:

- Backend integration for product and inventory management.
- User authentication and personalised accounts.
- Product detail pages.
- Wishlist functionality.
- Secure payment gateway integration.
- Order tracking and order history.
- Database-backed product catalogue.
- Customer reviews and ratings.

## Project Scope

NOVA MART is a frontend-focused e-commerce demonstration.

The shopping cart and product interactions work within the browser. Checkout is a demonstration interaction and does not process real payments or create actual orders. Newsletter and account interfaces do not connect to external services.

No backend or database is required to run the current application.

## Author
**Kinjal**

Developed as part of the EasyFix Expert Technical Assessment.

---

*Designed with attention to detail. Built for a seamless shopping experience.*
