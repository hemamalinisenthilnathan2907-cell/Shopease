# E-COMMERCE WEBSITE – DEVELOPMENT PLAN

## 1. Project Overview

The E-Commerce Website is a frontend web application developed using React.js, HTML, CSS and JavaScript. It provides an online shopping platform where users can browse different products, search for items, view product details, add products to their shopping cart and proceed with the checkout process.

The main objective of this project is to develop a simple, responsive and user-friendly online shopping website with easy navigation and organised product displays.

## 2. Pages and Main Features

### 2.1 Home Page

- Display the website logo and navigation bar.
- Provide a homepage banner.
- Display different product categories.
- Show featured and popular products.
- Include shopping and product exploration options.
- Display footer information and website links.

### 2.2 Product List Page

- Display all available products.
- Provide a search option.
- Include category-based product filtering.
- Provide product sorting options.
- Display products in a grid layout.
- Allow users to select products.

### 2.3 Product Detail Page

- Display the selected product image.
- Show product name and price.
- Display product descriptions.
- Provide product specifications.
- Include quantity selection.
- Provide an Add to Cart button.
- Display related products.

### 2.4 Shopping Cart Page

- Display all selected products.
- Show product images, names and prices.
- Allow users to increase or decrease quantities.
- Provide options to remove products.
- Calculate subtotal and total amount.
- Include a Proceed to Checkout option.

### 2.5 Checkout Page

- Collect customer information.
- Provide delivery address details.
- Include payment method options.
- Display selected products and order summary.
- Calculate the final amount.
- Provide a Place Order button.
- Validate customer information.

### 2.6 Login Page

- Provide email and password fields.
- Include a Remember Me option.
- Provide a Forgot Password link.
- Include a Login button.
- Provide an option to create a new account.
- Validate login form inputs.

## 3. Reusable UI Components

The following reusable components will be developed to maintain consistency across the application:

- **Navbar** – Provides navigation between website pages.
- **Footer** – Displays website information and links.
- **ProductCard** – Displays product images, names and prices.
- **Button** – Provides reusable buttons for different actions.
- **SearchBar** – Allows users to search for products.
- **QuantitySelector** – Allows users to update product quantities.
- **InputField** – Provides reusable form input fields.
- **CartItem** – Displays individual products in the shopping cart.

## 4. Navigation and User Flow

The application will follow this navigation flow:

1. Users enter the Home Page.
2. Users navigate to the Product List Page.
3. Users search, filter and select products.
4. Users view individual product details.
5. Users add products to the Shopping Cart.
6. Users review and update their cart items.
7. Users proceed to the Checkout Page.
8. Users enter their personal and delivery information.
9. Users select a payment method.
10. Users place their order.

The Login Page allows users to access their accounts.

Navigation links will be provided through the common navigation bar.

## 5. Functional Requirements and Form Validations

### Functional Requirements

- Display products in an organised layout.
- Navigate between all six pages.
- Search for available products.
- Filter products based on categories.
- View individual product information.
- Add products to the shopping cart.
- Update product quantities.
- Remove products from the cart.
- Calculate subtotal and total amounts automatically.
- Collect customer details during checkout.
- Provide login functionality.

### Form Validations

- Email address must follow a valid email format.
- Password field must not be empty.
- Required customer information must be provided.
- Phone number must contain valid digits.
- Postal code must follow the appropriate format.
- Payment method must be selected before placing an order.

## 6. Suggested Project Folder Structure

    ecommerce-website/
    │
    ├── public/
    │
    ├── src/
    │   ├── components/
    │   │   ├── Navbar.jsx
    │   │   ├── Footer.jsx
    │   │   ├── ProductCard.jsx
    │   │   ├── Button.jsx
    │   │   ├── SearchBar.jsx
    │   │   ├── QuantitySelector.jsx
    │   │   ├── InputField.jsx
    │   │   └── CartItem.jsx
    │   │
    │   ├── pages/
    │   │   ├── Home.jsx
    │   │   ├── ProductList.jsx
    │   │   ├── ProductDetail.jsx
    │   │   ├── Cart.jsx
    │   │   ├── Checkout.jsx
    │   │   └── Login.jsx
    │   │
    │   ├── assets/
    │   │
    │   ├── App.jsx
    │   ├── App.css
    │   └── main.jsx
    │
    ├── package.json
    └── README.md

## 7. Technologies Required

- **HTML5** – Provides the basic structure of web pages.
- **CSS3** – Used for styling and responsive layouts.
- **JavaScript** – Implements website functionality.
- **React.js** – Used to build reusable UI components.
- **Vite** – Used for project setup and development server.
- **React Router DOM** – Handles navigation between pages.
- **VS Code** – Used as the code editor.
- **Git and GitHub** – Used for version control and project management.

## 8. Development and Testing Order

### Development Order

1. Set up the React project using Vite.
2. Create the project folder structure.
3. Install the required dependencies.
4. Develop the common Navbar and Footer components.
5. Develop the Home Page.
6. Develop the Product List Page.
7. Develop the Product Detail Page.
8. Develop the Shopping Cart Page.
9. Develop the Checkout Page.
10. Develop the Login Page.
11. Connect all pages using React Router DOM.
12. Implement product search and filtering.
13. Implement shopping cart functionality.
14. Apply CSS styling and responsive design.

### Testing Order

1. Check whether all six pages load correctly.
2. Test navigation between pages.
3. Check product search and filtering.
4. Test product detail displays.
5. Verify Add to Cart functionality.
6. Check quantity updates and product removal.
7. Verify subtotal and total calculations.
8. Test checkout form validations.
9. Test login form validations.
10. Check website responsiveness.

## 9. Expected Outcome

The expected outcome of this project is a simple, responsive and user-friendly E-Commerce Website with six connected pages. Users can browse different products, view product information, search for items, manage their shopping cart and proceed through the checkout process.

The website will provide an organised shopping experience with reusable React components, smooth navigation and essential e-commerce functionalities.

The project will be developed step by step using React.js and related frontend technologies.
