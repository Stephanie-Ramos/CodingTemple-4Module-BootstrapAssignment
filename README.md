# Bootstrap Registration Page Assignment

## Overview

This project demonstrates the use of **Bootstrap 5 components, utilities, and responsive web design principles** to create a responsive registration webpage.

The assignment incorporates HTML5, CSS3, and Bootstrap 5.3.7 to build a structured webpage featuring a registration form, sample registered users table, responsive images, navigation bar, and interactive Bootstrap components.

The updated project emphasizes **semantic HTML, accessibility, form validation, maintainable CSS organization, and mobile-friendly layouts**.

**[🚀 Live Demo – Bootstrap Registration Page](https://stephanie-ramos.github.io/CodingTemple-4Module-BootstrapAssignment/)**

## Technologies Used

- HTML5
- CSS3
- Bootstrap 5.3.7
- Bootstrap CDN
- Responsive Web Design
- Semantic HTML
- Web Accessibility (ARIA attributes)

## Project Structure

```text
BootstrapAssignment/
│
├── index.html
├── style.css
└── README.md
```

## Features Implemented

### 1. Registration Form

Created an accessible registration form using Bootstrap form components and responsive grid utilities.

**Form fields include:**
- First Name
- Last Name
- Email Address
- Password
- Terms and Conditions checkbox

**Improvements:**
- Used Bootstrap's grid system to display First Name and Last Name fields side-by-side on medium and larger screens.
- Added `required` attributes for form validation.
- Added email input validation using `type="email"`.
- Implemented a minimum password length of eight characters using `minlength="8"`.
- Added `name` attributes for form fields.
- Included autocomplete attributes to improve usability.
- Used `aria-describedby` to associate form instructions with their respective inputs.
- Styled the registration button using `btn btn-success`.

**Note:** The registration form currently demonstrates front-end validation. It does not store submitted user information or connect to a database.

### 2. Responsive Data Table

Created a Bootstrap table displaying sample registered user information.

**Features:**
- Includes First Name, Last Name, and Email columns.
- Uses hard-coded sample user data.
- Includes a descriptive table caption.
- Uses semantic table headers with `scope="col"`.

**Bootstrap utilities:**
- `table`
- `table-striped`
- `table-hover`
- `table-dark`
- `table-responsive`

The responsive table container allows users to view and navigate the table on smaller screens.

### 3. Responsive Images

Implemented responsive images using Bootstrap image utilities.

**Features:**
- Added a responsive landscape image.
- Added a circular profile image.
- Included descriptive alternative text using `alt` attributes.
- Applied image dimensions and object-fit styling.
- Used lazy loading with `loading="lazy"`.

**Bootstrap classes:**
- `img-fluid`
- `w-100`
- `rounded-circle`

Custom CSS classes:
- `.hero-image`
- `.profile-image`

### 4. Bootstrap Button Utilities

Created two buttons to demonstrate Bootstrap display and styling utilities.

**Button examples:**

1. **Always Visible Button**
   - Uses `btn btn-primary`.
   - Remains visible across all screen sizes.

2. **Responsive Visibility Button**
   - Uses `btn btn-warning`.
   - Uses `d-none d-md-inline-block`.
   - Hidden on small screens and visible on medium and larger screens.

### 5. Responsive Navigation Bar

Built a responsive navigation bar using Bootstrap components.

**Navigation links:**
- Home
- About
- Contact

**Features:**
- Dark navigation background.
- Responsive collapsible hamburger menu.
- Navigation links aligned to the right on larger screens.
- Accessible navigation label and toggle button.
- Active navigation state using `aria-current="page"`.

**Bootstrap classes and components:**
- `navbar`
- `navbar-expand-lg`
- `navbar-dark`
- `bg-dark`
- `navbar-toggler`
- `collapse`
- `navbar-collapse`
- `ms-auto`

### 6. Semantic HTML and Accessibility

Improved the webpage's structure and accessibility by incorporating semantic HTML elements and accessibility attributes.

**Semantic elements:**
- `<header>` for the page introduction.
- `<main>` for primary webpage content.
- `<section>` for individual content areas.
- `<footer>` for footer information.
- `<nav>` for website navigation.
- `<address>` for contact information.

**Accessibility improvements:**
- Added descriptive image alternative text.
- Associated form labels with their corresponding inputs.
- Included ARIA attributes where appropriate.
- Added descriptive table captions.
- Used semantic table headers.
- Added accessible navigation labels.
- Included clear form instructions.

### 7. Organized CSS and Styling

Updated `style.css` to improve readability, organization, and maintainability.

CSS is organized into the following sections:

- Global Styles
- Headings
- Navigation
- Form Styling
- Table Styling
- Image Styling
- Button Styling
- Footer
- Responsive Design

**Additional styling improvements:**
- Consistent typography and colors.
- Improved form input focus states.
- Rounded image corners.
- Profile image borders.
- Button hover transitions.
- Consistent spacing and visual hierarchy.

### 8. Responsive Web Design

The webpage uses Bootstrap's responsive layout system and custom CSS media queries to accommodate different screen sizes.

**Responsive features include:**
- Bootstrap container layouts.
- Responsive grid columns.
- Mobile-friendly navigation.
- Responsive images.
- Horizontally scrollable tables when needed.
- Responsive button visibility.
- Adjusted heading sizes.
- Mobile-specific image dimensions.
- Full-width buttons on smaller screens.

The webpage is designed to adapt to desktop, tablet, and mobile devices.

## Installation and Usage

1. Clone or download this repository.

2. Open the project folder in Visual Studio Code.

3. Open `index.html` in a web browser.

4. Test the registration form and its built-in browser validation.

5. Resize the browser window to test responsive layouts and Bootstrap components.

## Bootstrap CDN

This project uses Bootstrap 5.3.7 through CDN links.

**Bootstrap CSS:**

```html
<link
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.7/dist/css/bootstrap.min.css"
    rel="stylesheet"
>
```

**Bootstrap JavaScript Bundle:**

```html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.7/dist/js/bootstrap.bundle.min.js"></script>
```

## Future Improvements

Potential enhancements for future development include:

- Implement JavaScript form submission and dynamic user registration.
- Add client-side validation feedback.
- Store registered user information using a backend API and database.
- Implement edit and delete functionality for registered users.
- Add password visibility controls.
- Improve automated accessibility and responsive design testing.

## Learning Outcomes

Through this assignment, I practiced:

- Building webpage layouts with Bootstrap 5.
- Applying responsive grid and display utilities.
- Creating and styling HTML forms.
- Developing responsive navigation components.
- Displaying structured information using Bootstrap tables.
- Implementing semantic HTML and accessibility best practices.
- Organizing custom CSS for maintainability.
- Applying responsive design principles across different devices.

---

**Project:** Bootstrap Registration Page Assignment

**Technologies:** HTML5, CSS3, Bootstrap 5.3.7