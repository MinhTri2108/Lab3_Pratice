# Simple JavaScript Shopping Cart

## 🛒 What is this project?

This is a **front-end shopping cart application** built entirely with **HTML, CSS, and vanilla JavaScript**. It simulates the core functionality of an e-commerce cart interface without requiring a backend server or database.

It displays a list of products and allows a user to interact with a shopping cart to manage their order before checkout.

## 🤔 Why was this project created?

The primary goal of this project is to demonstrate and practice fundamental **DOM manipulation** and **JavaScript logic** for state management in a web application.

Specifically, it illustrates how to:
* Manage an array (the `cart` state) in response to user actions.
* Dynamically render HTML elements (product cards and cart items) based on data.
* Handle events (`click`) to update the application state.
* Calculate and display derived values, like item subtotals and the grand total.

It serves as an excellent, self-contained example for learning basic interactive web development.

## 🛠️ How does it work?

The application is structured into three main parts:

### 1. Data Structure (`products` and `cart`)
* **`products`**: A constant array of JavaScript objects that holds the fixed product catalog (ID, name, price).
* **`cart`**: A mutable global array that stores the items currently added by the user, including the product details and the **quantity**.

### 2. Core Logic (JavaScript Functions)
* **`addToCart(productId)`**: Adds a product to the `cart`. If the product is already there, it increments the quantity; otherwise, it adds a new item object.
* **`updateQuantity(itemId, change)`**: Changes an item's quantity (e.g., $+1$ or $-1$). If the quantity drops to zero or below, it calls `removeFromCart`.
* **`calculateTotal()`**: Iterates over the `cart` array to sum the price multiplied by the quantity for all items.

### 3. UI Rendering (Rendering Functions)
* **`renderProducts()`**: Loops through the `products` array and generates the necessary HTML to display each product card on the grid.
* **`renderCart()`**: Loops through the `cart` array, generating an HTML element for each item, calculating its subtotal, and displaying the quantity controls.
* **`updateCartUI()`**: The main function called after any state change. It triggers both `renderCart()` and updates the cart's overall total and the item count displayed in the header badge.

All functionality is driven by **event listeners** attached to the "Add to Cart," "+", and "-" buttons, which call the relevant logic functions and then refresh the UI.