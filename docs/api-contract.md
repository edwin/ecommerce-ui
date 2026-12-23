# API Contract

## GET /fragments/products
Returns a list of product cards. The response MUST NOT include a container element like `.product-grid`.

### Parameters
- `category` (optional): Filter products by category.
- `page` (optional): The page number for pagination (defaults to 1).

### Success Response
- Status: `200 OK`
- Content: HTML fragment

```html
<article class="product-card">
    <img src="/img/product1.jpg" alt="Product 1">
    <h3>Product 1</h3>
    <p>$10.00</p>
    <button hx-post="/fragments/cart" hx-vals='{"id": "1"}'>Add to Cart</button>
</article>
<!-- ... more products -->
<!-- The last product in the fragment triggers the next page load -->
<article class="product-card" 
         hx-get="/fragments/products?page=2" 
         hx-trigger="revealed" 
         hx-swap="afterend">
    <img src="/img/productN.jpg" alt="Product N">
    <h3>Product N</h3>
    <p>$10.00</p>
    <button hx-post="/fragments/cart" hx-vals='{"id": "N"}'>Add to Cart</button>
</article>
```

## GET /fragments/menu
Returns the sidebar menu categories.

### Success Response
- Status: `200 OK`
- Content: HTML fragment

```html
<nav>
    <ul class="menu-list">
        <li><a href="/products.html">All Products</a></li>
        <li><a href="/products.html?category=electronics">Electronics</a></li>
        <li><a href="/products.html?category=clothing">Clothing</a></li>
    </ul>
</nav>
```

## POST /fragments/cart
Adds a product to the cart.

### Parameters
- `id` (required): The product ID to add.

### Success Response
- Status: `200 OK`
- Content: HTML fragment (e.g., updated cart summary or success message)

```html
<div class="cart-update-success" aria-live="polite">
    Product added to cart!
</div>
```
