# DriveElite - Premium Car Rental Website

A modern, responsive car rental website built with HTML, CSS, and JavaScript.

## Features

### Navigation
- Fixed navigation bar that stays visible while scrolling
- Background color changes from transparent to dark on scroll
- Smooth hover effects with animated underlines
- Mobile-responsive hamburger menu

### Sections
- **Hero Section** - Eye-catching landing with animated content and car image
- **Our Premium Fleet** - Showcase of available vehicles with pricing
- **Why Choose Us** - Service highlights with interactive cards
- **Book Now** - Functional booking form with validation
- **Footer** - Contact information and quick links

### Animations
- Slide-in animations for hero content
- Fade-up animations on scroll for car cards
- Scale-in animations for service cards
- Hover effects with zoom and lift transformations
- Parallax scrolling effect on hero image
- Pulsing background decorative element

### Responsive Design
- Desktop (1024px+)
- Tablet (768px - 1024px)
- Mobile (below 768px)

## Project Structure

```
project 1/
├── index.html          # Main HTML structure
├── style.css           # All styles and animations
├── scripyt.js          # JavaScript functionality
├── README.md           # Project documentation
└── assests/
    ├── hero-car (1).jpg    # Hero section image
    ├── car-model-1.jpg     # Sports Coupe image
    ├── car-model-2.jpg     # Luxury Sedan image
    └── car-model-3.jpg     # Premium SUV image
```

## Technologies Used

- **HTML5** - Semantic markup structure
- **CSS3** - Styling, animations, and responsive design
  - CSS Custom Properties (variables)
  - Flexbox and Grid layouts
  - Keyframe animations
  - Media queries
- **JavaScript (ES6+)** - Interactivity
  - Intersection Observer API for scroll animations
  - DOM manipulation
  - Form validation
  - Event handling

## Getting Started

1. Clone or download the project folder
2. Open `index.html` in a web browser
3. No build tools or server required

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge

## Customization

### Colors
Edit CSS variables in `style.css`:
```css
:root {
    --primary-color: #ff6b35;
    --secondary-color: #1a1a2e;
    --accent-color: #16213e;
}
```

### Images
Replace images in the `assests/` folder with your own. Recommended dimensions:
- Hero image: 800x600px or larger
- Car model images: 600x400px (landscape)

### Content
Edit text content directly in `index.html`

## Form Functionality

The booking form includes:
- Required field validation
- Date validation (return date must be after pickup)
- Success message on submission
- Auto-reset after submission

> **Note:** Form submission is handled client-side only. Connect to a backend service for actual booking functionality.

## License

Free to use for personal and commercial projects.
