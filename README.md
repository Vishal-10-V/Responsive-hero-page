# Responsive Hero Page

A modern, fully responsive landing page built with HTML and CSS using Flexbox for flexible layouts.

## Features

✅ **Responsive Design** - Works seamlessly on mobile, tablet, and desktop
✅ **Flexbox Layout** - Modern, flexible CSS grid system
✅ **Mobile-First Approach** - Optimized for all screen sizes
✅ **Modern Styling** - Gradient backgrounds, smooth transitions, and hover effects
✅ **Accessibility** - Semantic HTML and proper navigation structure

## File Structure

```
Responsive Hero Page/
├── index.html          # Main HTML file with hero section and features
├── styles.css          # Responsive CSS with Flexbox and media queries
└── README.md           # This file
```

## Responsive Breakpoints

The design uses the following breakpoints to ensure optimal viewing:

### 📱 Mobile (≤ 480px)
- Single column layout
- Compact navigation menu
- Larger touch-friendly buttons
- Stacked feature cards
- Reduced font sizes

### 📲 Tablet (481px - 768px)
- Two-column hero section (stacked on vertical)
- Medium-sized navigation
- Responsive padding and gaps
- Feature cards maintain grid layout

### 🖥️ Desktop (769px+)
- Full hero section with side-by-side layout
- Horizontal navigation menu
- Full-sized typography
- Three-column feature grid

## CSS Flexbox Usage

### Hero Section
```css
.hero {
    display: flex;
    flex-direction: row;      /* Row on desktop */
    align-items: center;
    justify-content: space-between;
    gap: 3rem;
}
```
On mobile, flexbox direction changes to `column` via media queries.

### Navigation Bar
```css
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
```

### Feature Cards Container
```css
.features-container {
    display: flex;
    flex-wrap: wrap;
    gap: 2rem;
}
```
Cards grow and shrink based on available space, wrapping on smaller screens.

## Key Responsive Features

1. **Flexible Navigation** - Stacks vertically on mobile, horizontal on desktop
2. **Hero Layout** - Changes from side-by-side to stacked layout
3. **Button Layout** - Full-width on mobile, inline on desktop
4. **Feature Cards** - 3-column on desktop, 1-column on mobile
5. **Typography** - Scales proportionally with screen size
6. **Images** - Responsive with max-width and auto height

## Getting Started

1. Open `index.html` in a web browser
2. Resize your browser window to see the responsive breakpoints in action
3. Test on mobile devices or use browser DevTools to simulate different screen sizes

## Browser Support

This page works on all modern browsers that support:
- Flexbox
- CSS Grid
- CSS Media Queries
- CSS Gradients

## Customization

You can easily customize:
- **Colors** - Update the gradient colors in header and buttons
- **Typography** - Modify font sizes and family in global styles
- **Spacing** - Adjust padding, margins, and gaps
- **Breakpoints** - Add or modify media query breakpoints as needed

## Tips for Testing Responsive Design

- Use Chrome DevTools (F12) → Responsive Design Mode (Ctrl+Shift+M)
- Test on actual devices
- Check all breakpoints: 480px, 768px, 1200px
- Verify touch-friendly button sizes (min 44x44px)
- Test on different orientations (portrait/landscape)

---

Built as a responsive design practice project using HTML, CSS, and Flexbox.
