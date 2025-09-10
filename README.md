# Sweet Dreams Bakery - 3D Website

A modern, responsive 3D website for a local bakery featuring interactive elements, contact form, and image gallery.

## Features

### 🎨 3D Design Elements
- **3D CSS Transforms**: Interactive cards with perspective and rotation effects
- **Parallax Scrolling**: Floating elements with depth and movement
- **Hover Animations**: 3D hover effects on gallery items and buttons
- **Floating Animations**: Smooth floating animations for decorative elements

### 📱 Responsive Design
- **Mobile-First Approach**: Optimized for all device sizes
- **Touch Interactions**: Enhanced mobile experience with touch support
- **Flexible Grid Layout**: Adaptive layouts that work on any screen size
- **Hamburger Navigation**: Mobile-friendly navigation menu

### 🖼️ Interactive Gallery
- **3D Card Flip Effects**: Gallery items flip to reveal more information
- **Category-Based Display**: Organized by product types (bread, pastries, cakes, etc.)
- **Smooth Animations**: CSS transitions and transforms for engaging interactions

### 📝 Contact Form
- **Form Validation**: Client-side validation with real-time feedback
- **3D Styling**: Modern form design with depth and shadows
- **Success Notifications**: User-friendly feedback system
- **Accessibility**: Proper labels and keyboard navigation

### ⚡ Performance Features
- **Optimized Animations**: Throttled scroll events for smooth performance
- **Intersection Observer**: Efficient scroll-based animations
- **Modern CSS**: Uses latest CSS features with fallbacks
- **Clean Code**: Well-organized and commented codebase

## File Structure

```
local-bakery/
├── index.html          # Main HTML structure
├── styles.css          # CSS with 3D effects and responsive design
├── script.js           # JavaScript for interactivity
└── README.md           # Project documentation
```

## Technologies Used

- **HTML5**: Semantic markup with accessibility features
- **CSS3**: Modern CSS with 3D transforms, animations, and responsive design
- **JavaScript (ES6+)**: Interactive functionality and form handling
- **Font Awesome**: Icons for visual elements
- **Google Fonts**: Typography (Dancing Script, Open Sans)

## Browser Support

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+
- Mobile browsers (iOS Safari, Chrome Mobile)

## Getting Started

1. **Clone or Download** the project files
2. **Open** `index.html` in a web browser
3. **Enjoy** the interactive 3D bakery website!

No build process or dependencies required - it's a pure HTML/CSS/JavaScript website.

## Key Features Explained

### 3D Effects
- **Perspective**: Creates depth using CSS `perspective` property
- **Transform3D**: Uses `rotateX`, `rotateY`, and `translateZ` for 3D positioning
- **Backface Visibility**: Hides the back of flipped cards until hover
- **Transform Style**: Preserves 3D context for nested elements

### Responsive Design
- **CSS Grid**: Flexible layouts that adapt to screen size
- **Media Queries**: Breakpoints for mobile, tablet, and desktop
- **Flexible Typography**: Scalable text using rem units
- **Touch-Friendly**: Large touch targets for mobile devices

### Interactive Elements
- **Smooth Scrolling**: Navigation links scroll smoothly to sections
- **Form Validation**: Real-time validation with visual feedback
- **Notification System**: Toast notifications for user feedback
- **Keyboard Navigation**: Full keyboard accessibility support

## Customization

### Colors
The website uses a warm bakery color scheme:
- Primary: `#d4a574` (Golden brown)
- Secondary: `#f4e4bc` (Light cream)
- Accent: `#b8956a` (Darker brown)

### Typography
- Headers: `Dancing Script` (cursive, elegant)
- Body: `Open Sans` (clean, readable)

### Adding Content
1. **Gallery Items**: Add new items to the `.gallery-grid` in HTML
2. **Contact Info**: Update the contact information in the contact section
3. **About Text**: Modify the about section content
4. **Images**: Replace icon placeholders with actual bakery photos

## Performance Tips

- Images should be optimized for web (WebP format recommended)
- Consider lazy loading for large images
- Minify CSS and JavaScript for production
- Use a CDN for external resources

## Future Enhancements

- **Image Gallery**: Replace icons with actual bakery photos
- **Online Ordering**: Add e-commerce functionality
- **Blog Section**: Add a blog for bakery news and recipes
- **PWA Features**: Make it installable as a mobile app
- **Backend Integration**: Connect contact form to email service

## License

This project is open source and available under the MIT License.

---

**Sweet Dreams Bakery** - Crafting delicious memories since 1985 🍰
