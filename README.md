# responsive-navbar

A clean, responsive, and accessible navigation bar component that adapts seamlessly across mobile, tablet, and desktop screens. Built with HTML, CSS, and JavaScript.

## Table of Contents

- [Demo](#demo)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [File Structure](#file-structure)
- [Customization](#customization)
- [License](#license)

## Demo

![Navbar Demo](https://res.cloudinary.com/ddkdywsk0/image/upload/v1708437837/navbar-demo.gif)

## Features

- Mobile-first responsive design using flexbox and media queries
- Hamburger menu toggle for small screens
- Accessible markup (ARIA labels, semantic HTML)
- Easy to integrate into any project

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/responsive-navbar.git
   ```
2. Navigate into the project directory:
   ```bash
   cd responsive-navbar
   ```

## Usage

1. Open `index.html` in your browser.
2. Modify the navigation links in the `<ul class="nav-links">` list.
3. Adjust styles in `port.css` or replace with your own stylesheet.
4. Customize the toggle behavior in `port.js` if needed.

## File Structure

```
responsive-navbar/
├── index.html     # Main HTML file
├── port.css       # Stylesheet for navbar and layout
├── port.js        # JavaScript for menu toggle
└── README.md      # Project documentation
```

## Customization

- **Colors & Fonts:** Update CSS variables in `port.css` under `:root`.
- **Breakpoints:** Adjust media queries for different screen sizes.
- **Icons:** Replace the Boxicons SVG or include your own icon font.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
