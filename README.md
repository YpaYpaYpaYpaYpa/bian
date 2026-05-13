# Dr. Sarah Chen - Researcher Portfolio Website

A modern, responsive static website showcasing the professional profile and research of a computational biologist.

## Overview

This is a professional researcher portfolio website built with pure HTML, CSS, and JavaScript. It features a clean, modern design that highlights:

- **Professional Profile** - Introduction and background
- **Research Areas** - Key research focus areas with descriptions
- **Publications** - Recent academic publications and works
- **Contact** - Easy way to get in touch

## Features

- ✨ Modern, responsive design
- 🎨 Beautiful gradient backgrounds and smooth animations
- 📱 Mobile-friendly layout
- ⚡ Fast loading - pure static HTML/CSS/JS (no frameworks)
- 🎯 Smooth scroll navigation
- 📧 Functional contact form
- ♿ Semantic HTML structure

## Project Structure

```
.
├── index.html           # Main HTML file
├── css/
│   └── style.css        # Styling
├── js/
│   └── script.js        # Interactivity
└── README.md            # This file
```

## Getting Started

### View Locally

Simply open `index.html` in your web browser to view the website.

```bash
# Using Python (Python 3)
python -m http.server 8000

# Using Python (Python 2)
python -m SimpleHTTPServer 8000

# Using Node.js (with http-server)
npx http-server
```

Then open `http://localhost:8000` in your browser.

## Customization

### Change Researcher Information

Edit the following in `index.html`:
- Name in hero section: `<h1>Dr. Sarah Chen</h1>`
- Title and description
- About section content
- Research areas
- Publications
- Contact information

### Customize Colors

Edit the CSS variables in `css/style.css`:

```css
:root {
    --primary-color: #2563eb;      /* Main blue color */
    --secondary-color: #1e40af;    /* Darker blue */
    --text-color: #1f2937;         /* Text color */
    --light-bg: #f9fafb;           /* Light background */
}
```

### Modify Hero Background

Change the gradient in `.hero` section of `css/style.css`:

```css
.hero {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Deployment

### GitHub Pages

1. Push this repository to GitHub
2. Go to Settings → Pages
3. Select "Deploy from a branch"
4. Choose main branch and root folder
5. Your site will be live at `https://yourusername.github.io/bian`

### Other Hosting Options

- Netlify (drag & drop deployment)
- Vercel (git integration)
- Any static hosting service

## Features Included

### Navigation
- Sticky navigation bar
- Smooth scroll to sections
- Active state indication

### Sections
1. **Hero Section** - Eye-catching introduction
2. **About** - Professional background and stats
3. **Research** - Research areas with icons
4. **Publications** - Recent academic works
5. **Contact** - Contact form and information

### Interactivity
- Smooth scroll navigation
- Form validation and submission
- Scroll animations
- Hover effects on cards

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Author

Created as a portfolio template for researchers and academics.

---

**Want to customize this for yourself?** Fork this repository and update the content to match your profile!
