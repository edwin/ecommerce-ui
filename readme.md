# Ecommerce UI Frontend

A standalone static frontend for an ecommerce storefront, built with a focus on simplicity, performance, and accessibility.

## Technology Stack

- **HTML5 & CSS3**: Semantic structure and custom properties for styling.
- **htmx 4.0.2**: High-performance hypermedia-driven interactions.
- **nginx**: Serving static files, Server Side Includes (SSI), and reverse proxying.
- **Docker & Docker Compose**: Containerized development environment.

## Key Features

- **Soft Pastel Theme**: Clean and modern UI using a specialized pastel color palette.
- **Mobile First**: Fully responsive design optimized for mobile devices (360px+).
- **No Client-Side State**: The backend owns all business logic (prices, totals, stock); the frontend renders HTML fragments.
- **Accessibility**: Semantic HTML, ARIA labels, and keyboard-navigable interface.
- **Strict Security**: Built to support a strict Content Security Policy (no inline scripts).

## Project Structure

- `public/`: The core frontend files.
  - `index.html`, `products.html`, `product.html`, `cart.html`, `checkout.html`: Main pages.
  - `partials/`: Shared components (header, footer, head) included via nginx SSI.
  - `css/`: Theme and layout styles.
  - `vendor/`: Self-hosted libraries (htmx).
- `nginx/`: Nginx configuration templates for production and mocking.
- `mocks/`: Sample HTML fragments for offline development.
- `docs/api-contract.md`: Documentation for the backend fragment endpoints.

## Development Setup

### Prerequisites

- Docker and Docker Compose

### Getting Started

1.  Clone the repository.
2.  Start the development environment:
    ```bash
    docker-compose up
    ```
3.  Access the application at `http://localhost:8080`.

The development environment uses a mock backend (served by nginx on port 8081) that provides HTML fragments from the `mocks/fragments/` directory.

## Backend Integration

This frontend follows a **Hypermedia API** pattern. It makes requests to `/fragments/*` endpoints which return HTML partials that htmx swaps into the DOM.

Refer to `docs/api-contract.md` for the full list of expected endpoints and their response formats.

## Styling

The project uses a custom pastel theme defined in `public/css/theme.css`. Use CSS variables for all styling to maintain consistency.

## Rules & Guidelines

- **No Server Code**: This is a static frontend. Do not add databases or backend logic.
- **No Bundlers**: No Webpack, Vite, or React. Use vanilla JS and htmx.
- **Self-Host Everything**: All assets (JS, fonts) must be local to the repository.
- **API First**: Always update `docs/api-contract.md` before implementing a new fragment interaction.
