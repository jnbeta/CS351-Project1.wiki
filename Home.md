```markdown
## Application Architecture

Meiko Labs is a client-side React Single Page Application (SPA) built with React, JSX, Bootstrap 5, custom CSS, and JavaScript. The application is organized into reusable components, separate page views, shared utility functions, and a JSON product data file.

The overall application structure is:

```text
index.html
└── React application
    ├── App.jsx
    ├── components/
    │   ├── Navigation.jsx
    │   ├── SiteLogo.jsx
    │   ├── ProductList.jsx
    │   ├── ProductCard.jsx
    │   ├── CartItem.jsx
    │   └── Footer.jsx
    ├── views/
    │   ├── HomeView.jsx
    │   ├── ShopView.jsx
    │   ├── ProductDetailView.jsx
    │   ├── AccountView.jsx
    │   ├── CreateAccountView.jsx
    │   └── CartView.jsx
    ├── data/
    │   └── products.json
    ├── utils/
    │   └── validators.js
    └── styles.css
```

`index.html` is the entry page for the application. React is started from `main.jsx`, which renders the main `App` component.

`App.jsx` acts as the main controller for the storefront. It stores application-wide state such as the shopping cart and signed-in user and decides which page view should be displayed.

The application uses hash-based client-side navigation. For example:

```text
#/                 Home
#/shop             Shop
#/product/SKU      Individual Product
#/account          Account/Login
#/create-account   Create Account
#/cart             Shopping Cart
```

Using hash-based routing allows the application to behave like a SPA without requiring a server-side routing system. This is also useful when hosting the project as static files on Google Cloud Storage.

---

## React Components

### App

`App.jsx` is the main application component.

Its responsibilities include:

- Determining the current application route
- Displaying the correct page view
- Maintaining shopping cart state
- Maintaining user/login state
- Adding products to the cart
- Updating cart quantities
- Removing products from the cart
- Calculating the total number of cart items
- Saving cart information in `localStorage`
- Saving the user session in `localStorage`
- Displaying temporary success notifications

React state is created using `useState()`.

For example:

```jsx
const [route, setRoute] = useState(getRoute);
const [cartItems, setCartItems] = useState(readCart);
const [user, setUser] = useState(readUser);
const [toast, setToast] = useState('');
```

`useEffect()` is used to respond to changes such as route changes and cart updates.

---

### Navigation

`Navigation.jsx` creates the navigation bar that appears throughout the application.

It contains links to:

- Home
- Shop
- Account
- Cart

The component receives the current cart item count and current user through props.

The navigation uses Bootstrap's responsive navbar and collapse functionality:

```jsx
<nav className="navbar navbar-expand-lg navbar-dark">
```

On smaller screens, the navigation automatically changes into a collapsible mobile menu.

The cart button also displays the current number of products using a Bootstrap badge.

---

### SiteLogo

`SiteLogo.jsx` contains the reusable Meiko Labs company identity.

Keeping the logo in its own component allows the same branding to be reused in multiple locations without duplicating JSX.

---

### ProductList

`ProductList.jsx` is responsible for displaying a collection of products.

It receives the product collection through props and uses JavaScript's `.map()` function to create a `ProductCard` component for each product.

Example:

```jsx
{visibleProducts.map((product) => (
  <div className="col-sm-6 col-xl-4" key={product.sku}>
    <ProductCard product={product} />
  </div>
))}
```

This satisfies the requirement to render React collections using `.map()`.

The component also supports pagination by selecting only the products that belong to the current page.

If there are no products to display, conditional rendering is used to display a "No products found" message.

---

### ProductCard

`ProductCard.jsx` is a reusable component that represents a single product.

It is used in two different ways.

In the regular catalog view, it displays:

- Product image
- Product name
- SKU
- Category
- Short description
- Price
- Link to the product detail page

In the detailed product view, it also displays:

- Larger product image
- Brand
- Long description
- Product options
- Quantity field
- Add to Cart button
- Reset button

The component uses props to receive product information.

It also uses React state to keep track of product options and quantity:

```jsx
const [selectedOptions, setSelectedOptions] = useState(initialOptions);
const [quantity, setQuantity] = useState(1);
```

Product options are dynamically rendered using `.map()`:

```jsx
{product.optionGroups.map((group) => (
  // option control
))}
```

This makes the component reusable even when different products have different options.

---

### CartItem

`CartItem.jsx` represents one line item in the shopping cart.

It displays:

- Product image
- Product name
- SKU
- Selected product options
- Quantity
- Individual product price
- Line total
- Remove button

The line total is calculated with JavaScript:

```jsx
const lineTotal = item.price * item.quantity;
```

The component sends quantity updates and remove events back to the parent component using callback props.

---

### Footer

`Footer.jsx` provides a reusable site footer so the application has a consistent layout across every view.

---

## Application Views

### HomeView

`HomeView.jsx` is the first view displayed when the site loads.

It contains:

- Meiko Labs hero section
- Company introduction
- Calls to action
- Laboratory equipment artwork
- Benefits/value sections
- Featured products

Featured products are rendered using the reusable `ProductCard` component.

---

### ShopView

`ShopView.jsx` provides the complete product catalog.

It includes:

- Product search
- Category filtering
- Product sorting
- Pagination
- Product result count

Several pieces of state are maintained with `useState()`:

```jsx
const [query, setQuery] = useState('');
const [category, setCategory] = useState('All');
const [sort, setSort] = useState('featured');
const [page, setPage] = useState(1);
```

Products can be searched by information including:

- Name
- Brand
- Category
- SKU
- Description

Products can also be sorted by:

- Featured/default order
- Price low to high
- Price high to low
- Name A-Z

Filtering and sorting are calculated with `useMemo()` so the values are recalculated only when the necessary data changes.

Pagination limits the catalog to 10 products at a time.

---

### ProductDetailView

`ProductDetailView.jsx` displays an individual laboratory product.

It reuses `ProductCard` in detail mode instead of creating a completely separate product component.

It also displays:

- Product features
- Technical specifications
- Breadcrumb navigation

Features are rendered with `.map()`:

```jsx
{product.features.map((feature) => (
  <li key={feature}>{feature}</li>
))}
```

Technical specifications are generated dynamically with `Object.entries()`.

If an invalid product SKU is requested, conditional rendering displays a "Product not found" message.

---

### AccountView

`AccountView.jsx` contains the customer login form.

It uses React state for form values and validation errors.

The form includes:

- Username/email
- Password
- Sign In button
- Reset button
- Link to Create Account

The application performs client-side validation before allowing the form to be submitted.

Conditional rendering is also used here.

If the user is not logged in, the login form is displayed.

If the user is logged in, the page instead displays the user's account information and a Sign Out button.

---

### CreateAccountView

`CreateAccountView.jsx` provides the registration form.

The form collects:

- Username
- Password
- Email
- Street address
- City
- State/province
- ZIP/postal code
- Phone number

Username, password, and email are required.

Address and phone fields are optional, but they are validated when the user enters values.

React state stores the form:

```jsx
const [form, setForm] = useState(emptyForm);
const [errors, setErrors] = useState({});
```

Validation errors are displayed using Bootstrap's `is-invalid` and `invalid-feedback` classes.

---

### CartView

`CartView.jsx` displays the current shopping cart.

It uses the reusable `CartItem` component for every item:

```jsx
{items.map((item) => (
  <CartItem
    key={item.key}
    item={item}
    onUpdateQuantity={onUpdateQuantity}
    onRemove={onRemove}
  />
))}
```

The cart displays:

- All selected products
- Product options
- Quantities
- Unit prices
- Line totals
- Number of products
- Subtotal
- Shipping information
- Estimated total

The subtotal is calculated using `reduce()`:

```jsx
const subtotal = items.reduce(
  (sum, item) => sum + item.price * item.quantity,
  0
);
```

If the cart is empty, conditional rendering displays an empty-cart message instead of the normal cart layout.

---

## Product Data

Product information is stored separately in:

```text
src/data/products.json
```

This keeps product data separate from the React presentation code.

Each product contains information such as:

```json
{
  "sku": "ML-BK-001",
  "name": "Borosilicate Beaker",
  "brand": "Meiko Labs",
  "category": "Glassware",
  "price": 12.99,
  "shortDescription": "Laboratory beaker for general measurement and mixing.",
  "image": "./images/beaker.svg"
}
```

The application imports the JSON collection and passes products into components using props.

This produces the following overall data flow:

```text
products.json
     |
     v
   App
     |
     v
 ShopView
     |
     v
ProductList
     |
   .map()
     |
     v
ProductCard
     |
     v
Rendered HTML
```

---

## Shopping Cart Functionality

The shopping cart is controlled primarily by `App.jsx`.

When a customer clicks **Add to Cart**, the selected product, quantity, and options are sent to the main application.

A unique cart key is created using the SKU and selected options.

This allows two versions of the same product with different options to exist as separate cart items.

If an identical product/options combination is already in the cart, its quantity is increased instead of creating a duplicate entry.

Quantity values are limited between 1 and 99.

The cart is saved in the browser using:

```javascript
localStorage.setItem('meiko-cart', JSON.stringify(cartItems));
```

This means the cart remains available if the customer refreshes the page.

No back-end database is required.

---

## Local Storage

The project uses browser `localStorage` for two features:

```text
meiko-cart
meiko-user
```

`meiko-cart` stores the customer's cart.

`meiko-user` stores the demo user session.

`useEffect()` automatically updates local storage whenever the corresponding React state changes.

This is only a client-side demonstration and does not replace a real account database or authentication server.

---

## Client-Side Form Validation

Validation functions are stored separately in:

```text
src/utils/validators.js
```

This keeps validation logic separate from the visual React components.

Validation checks include:

- Required username
- Username length and permitted characters
- Valid email format
- Required password
- Password length
- Uppercase letter requirement
- Lowercase letter requirement
- Number requirement
- ZIP/ZIP+4 format
- Phone number digit count
- City and state formatting

For example, account passwords require at least eight characters containing uppercase, lowercase, and numeric characters.

Errors are returned to the React form and displayed beside the appropriate input.

---

## Significant React and JavaScript Functionality

The project makes use of several important React and JavaScript concepts.

### React State

`useState()` is used for values that can change while the application is running, including:

- Shopping cart
- Logged-in user
- Product quantity
- Product options
- Search query
- Category
- Sort order
- Page number
- Form values
- Validation errors
- Notifications

---

### React Effects

`useEffect()` is used for side effects such as:

- Listening for URL/hash navigation changes
- Saving the cart to local storage
- Saving the current user to local storage
- Automatically removing success notifications after a delay

---

### useMemo

`useMemo()` is used for calculated values including:

- Cart item count
- Cart subtotal
- Available categories
- Filtered product results
- Sorted product results
- Default product options

---

### Event Handling

The application uses React event handlers throughout the interface.

Examples include:

```jsx
onClick={...}
onChange={...}
onSubmit={...}
```

These events control:

- Adding items to the cart
- Removing cart items
- Updating quantity
- Searching
- Filtering
- Sorting
- Pagination
- Login
- Account creation
- Logout
- Form reset

---

### Array `.map()`

`.map()` is used extensively to render React collections, including:

- Products
- Product options
- Categories
- Pagination controls
- Product features
- Cart items

---

### Array `.filter()`

`.filter()` is used for product searching/category filtering and for removing items from the cart.

Example:

```javascript
current.filter((item) => item.key !== key)
```

---

### Array `.reduce()`

`.reduce()` is used for calculations such as:

- Cart subtotal
- Total number of products in the cart

---

### Conditional Rendering

Conditional rendering is used throughout the application.

Examples include:

- Displaying the correct page
- Showing login or logged-in account content
- Showing an empty or populated cart
- Showing "Product not found"
- Showing "No products found"
- Showing validation errors
- Showing toast notifications
- Showing pagination only when multiple pages exist

---

## CSS and Bootstrap Design

The application combines Bootstrap 5 with a custom `styles.css` file.

Bootstrap provides the basic responsive layout system and reusable utility classes, while the custom CSS creates the specific Meiko Labs visual identity.

Bootstrap is used for:

- Responsive grid layouts
- Navigation
- Buttons
- Cards
- Forms
- Input controls
- Badges
- Pagination
- Flexbox utilities
- Spacing utilities
- Responsive display behavior
- Mobile navigation collapse

For example:

```jsx
<div className="col-sm-6 col-xl-4">
```

This tells Bootstrap to change the product grid according to screen size.

Bootstrap's mobile-first grid allows the application to automatically adapt from smaller mobile screens to desktop screens.

---

## Custom CSS

The custom CSS creates the Meiko Labs branding and visual style.

CSS variables are declared at the beginning of `styles.css`:

```css
:root {
  --meiko-navy: #0c2433;
  --meiko-blue: #0e6f8f;
  --meiko-cyan: #19a5b9;
  --meiko-mint: #dff7f4;
  --meiko-ice: #f4fafb;
  --meiko-ink: #13242f;
}
```

Using CSS custom properties makes the colors reusable and helps maintain visual consistency.

---

### Custom Hero Design

The home page hero uses multiple CSS gradients:

```css
.hero-section {
  background:
    radial-gradient(...),
    radial-gradient(...),
    linear-gradient(...);
}
```

This produces the laboratory-themed dark blue/cyan appearance without using a downloaded website template.

---

### Product Card Effects

Product cards include custom transitions:

```css
.product-card {
  transition: transform .2s ease, box-shadow .2s ease;
}

.product-card:hover {
  transform: translateY(-4px);
}
```

This creates a small raised effect when the mouse moves over a product.

---

### Responsive Images

Product artwork uses:

```css
object-fit: contain;
```

This allows laboratory equipment images to remain inside their display areas without becoming stretched or cropped.

---

### Responsive CSS

Bootstrap handles most responsive layout changes, but custom media queries are also used.

For example:

```css
@media (max-width: 991.98px) {
  /* tablet/smaller desktop adjustments */
}

@media (max-width: 575.98px) {
  /* phone adjustments */
}
```

On smaller screens, the application adjusts items such as:

- Hero sizing
- Product images
- Navigation
- Logo text
- Forms
- Cart layout
- Technical specification layout

This works together with Bootstrap's mobile-first responsive classes.

---

## Styling Approach

No third-party storefront theme or pre-built commercial website template was used.

The visual design of Meiko Labs was created specifically for this project using:

- Bootstrap 5 components and utility classes
- Custom CSS
- CSS variables
- CSS gradients
- Flexbox
- Bootstrap Grid
- CSS transitions
- Responsive media queries

Bootstrap provides the framework and responsive behavior, while the custom CSS controls the branding and appearance of the Meiko Labs storefront.

---

## Summary

The Meiko Labs application follows a component-based React architecture.

Reusable components such as `ProductList`, `ProductCard`, and `CartItem` prevent repeated code and communicate through props.

Application state is managed with React hooks such as `useState`, `useEffect`, and `useMemo`.

JavaScript is used for searching, filtering, sorting, pagination, calculations, client-side validation, local storage, event handling, and dynamic rendering.

Bootstrap 5 provides responsive/mobile-first layout behavior, while the custom CSS creates the Meiko Labs design and makes the storefront consistent across desktop, tablet, and mobile screen sizes.

The result is a responsive React SPA that demonstrates reusable components, props, React state, event handling, `.map()`, conditional rendering, client-side form validation, Bootstrap, HTML/JSX, CSS, and client-side JavaScript.
```