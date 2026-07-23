# Bootstrap Registration Page Assignment

## Overview

This project demonstrates the use of Bootstrap 5 components, utilities, and responsive design principles to create a fully responsive webpage. The assignment includes a registration form, data table, responsive images, buttons, and a navigation bar using Bootstrap components.

## Technologies Used

- HTML5
- CSS3
- Bootstrap 5.3.7
- Bootstrap CDN
- Responsive Web Design

## Project Structure

```
BootstrapAssignment/
│
├── index.html
├── style.css
└── README.md
```

## Features Implemented

### 1. Registration Form

- Created a registration form using Bootstrap form components.
- Includes:
  - First Name field
  - Last Name field
  - Email field
  - Password field
  - Terms and conditions checkbox
- Used Bootstrap grid layout to display First Name and Last Name fields side-by-side.
- Applied required validation to Email and Password fields.
- Added a Bootstrap styled submit button using:
  - `btn btn-success`

### 2. Responsive Data Table

- Created a Bootstrap table to simulate user submissions.
- Added hard-coded sample user data.
- Implemented Bootstrap table utilities:
  - `table`
  - `table-striped`
  - `table-hover`
- Wrapped the table in:
  - `table-responsive`
  
This allows the table to remain usable on smaller screen sizes.

### 3. Image and Button Utilities

- Added a responsive image using:
  - `img-fluid`
- Placed the image inside a:
  - `container-fluid`
- Added a circular image using:
  - `rounded-circle`

Created two buttons:
- A button visible on all screen sizes.
- A button hidden on small screens using:
  - `d-none`
  - `d-md-block`

### 4. Responsive Navigation Bar

- Built a responsive Bootstrap navigation bar.
- Added navigation links for:
  - Home
  - About
  - Contact
- Implemented a collapsible hamburger menu for smaller screens using:
  - `navbar-toggler`
  - `collapse`
  - `navbar-expand-lg`

### 5. Responsive Design

The project uses Bootstrap's responsive utilities and layout system, including:

- Containers
- Grid system
- Responsive images
- Responsive tables
- Display utilities
- Media queries

The webpage adapts to different screen sizes including desktops, tablets, and mobile devices.

## Installation and Usage

1. Clone or download this repository.

2. Open the project folder in Visual Studio Code.

3. Open `index.html` in a web browser.

4. Resize the browser window to test responsive features.

## Bootstrap CDN

This project uses Bootstrap through CDN links:

Bootstrap CSS:

```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.7/dist/css/bootstrap.min.css" rel="stylesheet">
```

Bootstrap JavaScript:

```html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.7/dist/js/bootstrap.bundle.min.js"></script>
```