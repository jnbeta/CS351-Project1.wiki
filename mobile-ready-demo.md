This is the project website that is shown from full screen to various mobile screen resolutions to show screenshots of the website running on larger and smaller (to mimic mobile device) resolutions (you can zoom in and out) and in the low resolution (like mobile phone) it should display navigation and other important features in a vertical format or similar to be more accessible on a lower resolution device.

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/d16294d3-c84b-48d3-855a-5e2d8006b398" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/ebc012d9-1b9f-49d9-bba7-4e305bfa993c" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/2b3cb259-8a86-4ee7-aaa3-8551a0795a56" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/efe5eec6-6b7e-4b7d-8f76-5ef98bf7b93c" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/b3c6361d-b323-4886-85ce-8d89a8db4019" />

## Responsive Design and Bootstrap Support

The Meiko Labs storefront was designed to work on both large desktop displays and smaller screens such as tablets and mobile phones. Bootstrap 5 provides most of the responsive behavior through its grid system, breakpoint-based utility classes, and responsive navigation components. I also added custom CSS media queries to make some parts of the interface more comfortable to use on smaller screens.

### Bootstrap Responsive Grid

Bootstrap uses a mobile-first responsive grid system. The page is divided into rows and columns, and column widths can change automatically depending on the current screen size.

For example, the product catalog uses Bootstrap column classes similar to:

```jsx
<div className="col-sm-6 col-xl-4">
  <ProductCard product={product} />
</div>
```

These classes mean:

- On very small screens, such as a phone, each product takes the full available width and the products appear vertically.
- At the `sm` breakpoint and above, `col-sm-6` makes each product use half of the row, allowing two products per row.
- At the `xl` breakpoint and above, `col-xl-4` makes each product use one-third of the row, allowing three products per row.

This allows the same React component to automatically change from a vertical mobile layout to a wider multi-column desktop layout without needing separate desktop and mobile pages.

Conceptually, the layout changes like this:

```text
Small/mobile screen:

+----------------------+
|      Product 1       |
+----------------------+
|      Product 2       |
+----------------------+
|      Product 3       |
+----------------------+


Medium screen:

+------------+------------+
| Product 1  | Product 2  |
+------------+------------+
| Product 3  | Product 4  |
+------------+------------+


Large screen:

+----------+----------+----------+
| Product 1| Product 2| Product 3|
+----------+----------+----------+
```

Bootstrap's `container`, `row`, and column classes are also used throughout the application so content stays aligned and does not extend directly to the edge of the browser window.

---

## Responsive Navigation

The navigation bar uses Bootstrap's responsive navbar system.

An example of the main navigation structure is:

```jsx
<nav className="navbar navbar-expand-lg navbar-dark">
```

The important class is:

```text
navbar-expand-lg
```

This tells Bootstrap to display the full horizontal navigation when the screen is large enough. Below Bootstrap's `lg` breakpoint, the navigation changes into a collapsible mobile menu.

The mobile menu button uses Bootstrap's navbar toggler:

```jsx
<button
  className="navbar-toggler"
  type="button"
  data-bs-toggle="collapse"
  data-bs-target="#mainNav"
>
  <span className="navbar-toggler-icon"></span>
</button>
```

The navigation links are placed inside the matching collapsible element:

```jsx
<div className="collapse navbar-collapse" id="mainNav">
  ...
</div>
```

On a large screen, the navigation might appear horizontally:

```text
MEIKO LABS     Home    Shop    Account    Cart
```

On a smaller phone-sized screen, it changes to a menu button:

```text
MEIKO LABS                         ☰
```

When the user presses the menu button, the navigation links are displayed vertically:

```text
MEIKO LABS                         ☰

Home
Shop
Account
Cart
```

This makes the navigation easier to read and select on a lower-resolution or narrow device.

Bootstrap's JavaScript bundle handles opening and closing the navigation menu through the `data-bs-toggle="collapse"` and `data-bs-target` attributes. Therefore, I did not need to manually calculate the screen width with JavaScript.

---

## Bootstrap Breakpoints

Bootstrap provides predefined responsive breakpoints.

Some of the important Bootstrap breakpoints used by the application are:

| Breakpoint | Approximate Width | Typical Device |
|---|---:|---|
| Extra small | Below 576px | Phones |
| `sm` | 576px and above | Large phones |
| `md` | 768px and above | Tablets |
| `lg` | 992px and above | Laptops/desktops |
| `xl` | 1200px and above | Large desktops |

Classes such as:

```text
col-sm-6
col-xl-4
navbar-expand-lg
```

use these breakpoints to change the layout automatically.

For example:

```text
col-sm-6
```

means that once the display is at least the `sm` breakpoint, the element takes six of Bootstrap's twelve columns, or approximately half the available row.

Similarly:

```text
col-xl-4
```

means that on an extra-large screen the element takes four of twelve columns, or approximately one-third of the row.

---

## Bootstrap Utility Classes

Bootstrap utility classes are also used to control spacing, alignment, sizing, and flexbox behavior without requiring a separate CSS rule for every element.

Examples of common Bootstrap utilities used throughout the storefront include classes such as:

```text
d-flex
align-items-center
justify-content-between
gap-2
mb-3
mt-4
px-3
py-2
w-100
```

These utilities help the layout respond cleanly at different sizes.

For example, Bootstrap spacing utilities provide enough space between buttons, form controls, product information, and sections without using fixed pixel positioning.

Using Bootstrap utilities also avoids layouts that depend on exact screen dimensions. Instead, the content naturally adjusts according to the available space.

---

## Vertical Mobile Layout

An important goal of the responsive design was making major features appear in a more vertical format on smaller devices.

On desktop screens, the application can take advantage of horizontal space and place multiple pieces of content beside each other.

For example:

```text
Desktop:

+---------------------+---------------------+
|   Product Image     | Product Information |
|                     | Price               |
|                     | Options             |
|                     | Quantity            |
|                     | Add to Cart         |
+---------------------+---------------------+
```

On a smaller screen, Bootstrap columns naturally wrap and stack:

```text
Mobile:

+--------------------------+
|      Product Image       |
+--------------------------+
| Product Information      |
| Price                    |
| Options                  |
| Quantity                 |
| Add to Cart              |
+--------------------------+
```

This approach is also used for other areas of the application, including forms, shopping cart information, and page sections.

The result is that users do not have to horizontally scroll across the page to access important controls.

---

## Responsive Product Cards

Product cards are designed to expand or shrink based on their Bootstrap column.

The image area also uses responsive CSS so the SVG product artwork remains properly contained inside the card.

For example:

```css
.product-card img {
  object-fit: contain;
}
```

`object-fit: contain` prevents the laboratory equipment image from being stretched or cropped when its container changes size.

The product card also uses a CSS transition:

```css
.product-card {
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.product-card:hover {
  transform: translateY(-4px);
}
```

This visual effect is mainly useful for mouse users on larger displays, but it does not interfere with the mobile layout.

---

## Custom CSS Media Queries

Bootstrap handles most of the responsiveness, but I also added custom CSS media queries for additional adjustments.

For example:

```css
@media (max-width: 991.98px) {
  /* Adjustments for tablets and smaller screens */
}
```

The value `991.98px` is just below Bootstrap's `lg` breakpoint of `992px`.

This allows custom styling to activate at approximately the same point where Bootstrap changes the navigation into its collapsed mobile format.

I also use a smaller mobile breakpoint:

```css
@media (max-width: 575.98px) {
  /* Adjustments specifically for phone-sized displays */
}
```

This is just below Bootstrap's `sm` breakpoint of `576px`.

These custom media queries are used to make smaller-screen elements more practical, including adjustments to areas such as:

- Hero content
- Product images
- Navigation spacing
- Logo sizing
- Forms
- Shopping cart layout
- Product detail information
- Technical specification sections

The custom CSS works together with Bootstrap instead of replacing Bootstrap's responsive system.

---

## Mobile-First Design

Bootstrap is a mobile-first framework.

This means the basic layout works on the smallest screens first, and additional Bootstrap classes enhance the layout as more horizontal space becomes available.

For example:

```jsx
className="col-sm-6 col-xl-4"
```

does not specify an extra-small column size.

Therefore, the Bootstrap column initially takes the full width on a small phone. Bootstrap then changes it to half width at `sm` and one-third width at `xl`.

This is useful because accessibility and readability on small screens are treated as the default instead of being added as an afterthought.

---

## React and Responsiveness

The React application does not need separate React components for desktop and mobile layouts.

For example, I did not create:

```text
DesktopProductCard
MobileProductCard
```

Instead, the same reusable component is rendered at every resolution:

```jsx
<ProductCard product={product} />
```

Bootstrap and CSS determine how that component is arranged based on the current screen width.

This keeps the React code simpler and prevents duplicate components.

React still handles the interactive functionality regardless of screen size, including:

- Adding products to the cart
- Updating quantities
- Selecting product options
- Searching products
- Filtering products
- Sorting products
- Pagination
- Login and account forms
- Client-side validation
- Cart management

Therefore, changing the screen size changes the presentation of the application but does not change its functionality.

---

## JavaScript Used for Responsive Navigation

Bootstrap's own JavaScript bundle is used for the collapsible mobile navigation.

The React component contains attributes such as:

```jsx
data-bs-toggle="collapse"
data-bs-target="#mainNav"
```

Bootstrap detects these attributes and controls the menu.

Because Bootstrap already provides this functionality, custom JavaScript such as the following was not necessary:

```javascript
if (window.innerWidth < 992) {
  // manually create mobile navigation
}
```

Avoiding manual width detection makes the application easier to maintain because Bootstrap and CSS automatically react when the browser is resized.

---

## Testing Different Screen Sizes

The responsive design can be tested by resizing the browser window or by using the browser's developer tools.

For example, the application can be tested at widths similar to:

```text
1440px - Large desktop
1200px - Desktop
992px  - Small desktop / large tablet
768px  - Tablet
576px  - Large phone
375px  - Typical mobile phone
320px  - Small mobile phone
```

As the available width becomes smaller:

1. Product columns decrease from three products per row to two and eventually one.
2. The navigation changes from a horizontal navbar into a collapsible menu.
3. Side-by-side sections stack vertically.
4. Forms use more of the available screen width.
5. Product details become vertically organized.
6. Images resize within their containers.
7. Buttons and interactive controls remain accessible without horizontal scrolling.

---

## Summary

The Meiko Labs application supports different screen sizes primarily through Bootstrap 5's responsive system.

The main responsive techniques include:

- Bootstrap's 12-column responsive grid
- Breakpoint classes such as `sm`, `lg`, and `xl`
- Responsive product columns such as `col-sm-6 col-xl-4`
- Bootstrap's `navbar-expand-lg` responsive navigation
- Bootstrap's `collapse` JavaScript component for the mobile menu
- Flexbox, alignment, spacing, and width utility classes
- Mobile-first page construction
- Custom CSS media queries at approximately `992px` and `576px`
- Responsive product images using CSS such as `object-fit: contain`
- Vertical stacking of important information on narrow screens

The application does not require separate desktop and mobile React components. The same React components are reused at every screen size, while Bootstrap and custom CSS determine how those components are presented.

This makes the site usable at both high and low resolutions while keeping important features such as navigation, products, account forms, and the shopping cart accessible on mobile devices.