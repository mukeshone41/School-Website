# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Development Commands

### Local Development
```bash
# Open website directly in browser
start index.html

# Run local development server using Python
python -m http.server 8000
# Then navigate to http://localhost:8000

# Alternative using Node.js (if available)
npx http-server -p 8000

# Using PHP (if available)
php -S localhost:8000
```

### Testing & Validation
```bash
# Validate HTML (if html-validator is installed)
html-validate index.html

# Check CSS syntax (if stylelint is available)
stylelint css/style.css

# Check JavaScript syntax (if eslint is available)
eslint js/script.js

# Check for broken links (if linkchecker is available)
linkchecker index.html
```

### File Operations
```bash
# View project structure
tree /f
# On Windows without tree: dir /s

# Search for specific content in files
findstr /s "className" *.html *.css *.js
# On Unix/Linux: grep -r "className" . --include="*.html" --include="*.css" --include="*.js"

# Check file sizes
dir *.* | find "File(s)"
```

## Project Architecture

### Frontend Structure
This is a **pure frontend static website** built with vanilla HTML, CSS, and JavaScript. It follows a traditional multi-section single-page application (SPA) pattern.

**Core Files:**
- `index.html` - Main HTML document containing all page sections
- `css/style.css` - Single stylesheet with comprehensive responsive design
- `js/script.js` - JavaScript handling all interactive functionality

### Section Architecture
The website uses a **vertical sectioned layout** with the following main areas:

1. **Header/Navigation** - Fixed positioned navbar with mobile hamburger menu
2. **Hero Section** - Landing area with gradient background and call-to-action
3. **About Section** - School information with animated statistics counters
4. **Academics Section** - Program cards showing educational offerings  
5. **Admissions Section** - Application process and important dates
6. **Events Section** - Upcoming school events with date display
7. **Contact Section** - Contact information and functional demo form
8. **Footer** - Copyright and social media links

### CSS Architecture
- **Reset-first approach** - Universal box-sizing and margin/padding reset
- **CSS Grid & Flexbox layouts** - Modern responsive design techniques
- **CSS Custom Properties** - Consistent color scheme and spacing
- **Mobile-first responsive design** - Breakpoints at 768px, 480px
- **Animation system** - CSS animations with JavaScript Intersection Observer triggers

### JavaScript Architecture
The JavaScript follows a **modular event-driven pattern** with these key systems:

**Core Systems:**
- **Navigation Management** - Mobile menu toggle, smooth scrolling, active link highlighting
- **Scroll Effects** - Header background changes, parallax hero section
- **Animation Engine** - Intersection Observer for scroll-triggered animations  
- **Form Handling** - Contact form validation with notification system
- **Counter Animation** - Statistics number counting animation
- **Interactive Enhancements** - Hover effects, button feedback, typing effects

**Key Design Patterns:**
- Event delegation for performance
- Intersection Observer API for scroll animations
- CSS-in-JS for dynamic styling
- Graceful degradation with feature detection

### Styling System
**Color Palette:**
- Primary: `#3498db` (Blue) 
- Secondary: `#2c3e50` (Dark Blue)
- Accent: `#e74c3c` (Red)
- Success: `#27ae60` (Green)
- Background: `#f8f9fa` (Light Gray)

**Typography:**
- Font Stack: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif
- Heading hierarchy: h1 (3.5rem) → h2 (2.5rem) → h3 (1.5rem)

### Responsive Strategy
- **Desktop-first design** with mobile adaptations
- **Breakpoint system**: 1200px+ (Desktop), 768-1199px (Tablet), 480-767px (Mobile), <480px (Small Mobile)
- **Grid system**: CSS Grid for main layouts, Flexbox for components
- **Mobile navigation**: Transforms to hamburger menu with slide-out panel

## Development Practices

### File Organization
- **Single-file sections** - All HTML in one file for simplicity
- **Asset separation** - CSS and JS in dedicated folders
- **Images folder** - Placeholder for future image assets
- **Flat structure** - No deep nesting, all main files in root

### JavaScript Patterns
- **DOMContentLoaded initialization** - All code waits for DOM ready
- **Feature detection** - Check for element existence before manipulation
- **Error handling** - Graceful fallbacks for missing elements
- **Modern ES6+ syntax** - Arrow functions, const/let, template literals

### CSS Methodology
- **Component-based styling** - Each section has dedicated styles
- **Utility classes** - Reusable container and layout classes
- **Transition consistency** - Uniform timing functions across animations
- **Cross-browser compatibility** - Vendor prefixes where needed

### Form Handling
- **Client-side validation** - Real-time feedback for form inputs
- **Demo submission** - Form shows success notification without backend
- **Progressive enhancement** - Works without JavaScript for basic functionality

## Key Implementation Details

### Mobile Navigation
The hamburger menu system uses CSS transforms to slide the navigation menu from off-screen. The JavaScript toggles classes while CSS handles the visual transitions.

### Animation System  
Animations are triggered by the Intersection Observer API when elements enter the viewport. Elements start with opacity 0 and translateY(50px), then animate to visible state.

### Statistics Counter
The animated counters use requestAnimationFrame for smooth number counting, parsing the target number from the HTML content and animating from 0 to target.

### Notification System
A custom notification system creates temporary DOM elements with positioning and auto-removal timers. Supports different types (success, error, info) with appropriate colors.

### Form Validation
Uses HTML5 validation attributes combined with JavaScript for enhanced UX. Email validation uses regex pattern matching with user feedback.

## Content Management

### Updating School Information
- **School details** - Edit content directly in `index.html` sections
- **Contact information** - Update address, phone, email in contact section
- **Events** - Modify event items in events section with date/description
- **Academic programs** - Edit program cards in academics section
- **Statistics** - Update numbers in about section stats

### Styling Customization  
- **Colors** - Modify CSS custom properties for consistent theme changes
- **Typography** - Update font-family declarations in base styles
- **Layout** - Adjust CSS Grid and Flexbox properties for section layouts
- **Animations** - Modify transition durations and easing functions

### Adding New Sections
1. Add HTML structure to `index.html`
2. Add navigation link to header menu
3. Create CSS styles in `style.css`
4. Add JavaScript functionality in `script.js` if needed
5. Update responsive styles for mobile compatibility

This is a production-ready static website that can be deployed to any web server or hosting platform without additional build steps.