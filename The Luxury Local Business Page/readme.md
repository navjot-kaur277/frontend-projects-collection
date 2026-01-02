# APEX CUTS - Premium Barber Shop Landing Page

A luxurious, dark-themed single-page website designed for high-end barbershops. Built with pure HTML and CSS, featuring smooth animations, responsive design, and an elegant gold-on-black color scheme.

![Project Preview](https://img.shields.io/badge/Status-Complete-success)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)

## ✨ Features

- **Elegant Dark Theme**: Sophisticated black background with luxurious gold (#b8860b) accents
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Smooth Animations**: Fade-in effects, hover transitions, and interactive elements
- **Service Showcase**: CSS Grid layout displaying 6 premium services with pricing
- **Interactive Elements**: Animated CTA buttons, hover effects on service cards
- **Location Integration**: Embedded Google Maps with custom dark mode styling
- **Contact Information**: Hours, phone, email, and address in elegant cards
- **Fixed Navigation**: Smooth-scrolling navigation bar that stays visible
- **Statistics Section**: Displays business credibility (years, clients, satisfaction)

## 🎨 Design Highlights

- Custom SVG hero background depicting an upscale barber shop
- Gold line animation that sweeps across service cards on hover
- CTA button with smooth fill transition effect
- Grayscale filtered Google Maps to match dark aesthetic
- Serif typography (Georgia) for premium feel
- Generous white space and padding for luxury presentation

## 📁 Project Structure

```
apex-cuts/
│
├── index.html          # Main HTML structure
├── style.css           # All styling and animations
└── README.md          # Project documentation
```

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A text editor (VS Code, Sublime Text, Atom, etc.)

### Installation

1. **Clone or Download** the project files
2. **Navigate** to the project folder
3. **Open** `index.html` in your browser

```bash
# If using a local server (optional)
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000

# Then open http://localhost:8000
```

### File Setup

Ensure your folder structure looks like this:

```
your-project-folder/
    ├── index.html
    └── style.css
```

The HTML file links to `style.css` via:
```html
<link rel="stylesheet" href="style.css">
```

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above (full experience)
- **Tablet**: 768px - 1199px (adjusted layouts)
- **Mobile**: Below 768px (stacked layouts, hidden navigation)

## 🎯 Sections Breakdown

### 1. Hero Section
- Full viewport height
- Custom SVG background
- Animated fade-in effect
- Call-to-action button with hover effect

### 2. Services Section
- 6 service cards in CSS Grid
- Hover animations (lift effect + gold line sweep)
- Clear pricing display
- Service descriptions

### 3. About Section
- Business introduction text
- Statistics showcase (years, clients, satisfaction)
- Centered layout with max-width container

### 4. Location Section
- Contact information in grid layout
- Hours, phone, email, address
- Embedded Google Maps with dark styling
- Map iframe with grayscale filter

### 5. Footer
- Copyright information
- Tagline
- Gold border accent

## 🎨 Color Palette

| Color | Hex Code | Usage |
|-------|----------|-------|
| Deep Black | `#0a0a0a` | Primary background |
| Charcoal | `#0f0f0f` | Section backgrounds |
| Dark Gray | `#141414` | Card backgrounds |
| Gold | `#b8860b` | Accent color (brand) |
| Light Gray | `#e8e8e8` | Primary text |
| Medium Gray | `#999` | Secondary text |

## 🛠️ Customization Guide

### Change Brand Colors

In `style.css`, find and replace:
- Gold: `#b8860b` → Your brand color
- Background: `#0a0a0a` → Your preferred dark shade

### Update Business Information

In `index.html`, modify:
- Logo text: Line 14
- Hero title: Line 24
- Services: Lines 31-68
- Contact details: Lines 93-111
- Google Maps: Line 114 (replace with your location)

### Add More Services

Copy a service card block in `index.html`:
```html
<div class="service-card">
    <h3>SERVICE NAME</h3>
    <p>Service description here.</p>
    <span class="price">$XX</span>
</div>
```

### Modify Google Maps

Replace the iframe `src` with your location:
1. Go to [Google Maps](https://maps.google.com)
2. Search your location
3. Click Share → Embed a map
4. Copy the iframe code
5. Replace in `index.html` line 114

## 🌟 Best Practices Used

- ✅ Semantic HTML5 elements
- ✅ CSS Grid and Flexbox for layouts
- ✅ Mobile-first responsive design
- ✅ Smooth CSS transitions and animations
- ✅ Accessible navigation with anchor links
- ✅ Clean, organized code structure
- ✅ No external dependencies (pure HTML/CSS)

## 🔧 Browser Compatibility

- ✅ Chrome (90+)
- ✅ Firefox (88+)
- ✅ Safari (14+)
- ✅ Edge (90+)
- ✅ Opera (76+)

## 📝 License

This project is free to use for personal and commercial purposes. Feel free to customize it for your business needs.

## 🤝 Credits

- Design & Development: Custom built
- Fonts: Georgia (system font)
- Icons: None (minimalist design)
- Maps: Google Maps Embed API

## 💡 Future Enhancements

Potential features to add:
- [ ] Online booking system integration
- [ ] Image gallery/portfolio section
- [ ] Customer testimonials slider
- [ ] Instagram feed integration
- [ ] Mobile hamburger menu
- [ ] Dark/Light mode toggle
- [ ] Barber profiles section
- [ ] Blog/News section

## 📞 Support

For questions or customization help, create an issue or contact your developer.

---

**Built with ❤️ for luxury barbershops everywhere**