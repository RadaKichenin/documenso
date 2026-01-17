# Documenso Blue Theme Guide

## 🎨 Overview

The application has been updated from a green-dominated theme to a **modern blue theme** with gradients. The theme supports both light and dark modes and uses a systematic approach with CSS custom properties and Tailwind CSS.

## 🏗️ Architecture

### 1. **CSS Variables** ([packages/ui/styles/theme.css](packages/ui/styles/theme.css))
- Primary source of truth for all theme colors
- Uses HSL format for color flexibility
- Supports light and dark modes automatically

### 2. **Tailwind Configuration** ([packages/tailwind-config/index.cjs](packages/tailwind-config/index.cjs))
- Maps CSS variables to Tailwind utility classes
- Extends with custom colors and gradients
- Applied across all packages

### 3. **Application Import** ([apps/remix/app/app.css](apps/remix/app/app.css))
- Main app imports the theme stylesheet
- Theme is automatically applied globally

## 🎨 New Blue Color Palette

### Primary Blue Colors

**Light Mode:**
```css
--primary: 217 91% 60%        /* Main blue: #3B82F6 */
--primary-foreground: 0 0% 100%   /* White text on blue */
```

**Dark Mode:**
```css
--primary: 217 91% 60%        /* Same blue (accessible in dark) */
--primary-foreground: 0 0% 100%   /* White text */
```

### Blue Scale (HSL format)
```css
--new-primary-50:  217, 91%, 98%  /* Lightest */
--new-primary-100: 217, 91%, 95%
--new-primary-200: 217, 91%, 88%
--new-primary-300: 217, 91%, 75%
--new-primary-400: 217, 91%, 65%
--new-primary-500: 217, 91%, 60%  /* Main */
--new-primary-600: 217, 91%, 50%
--new-primary-700: 217, 91%, 40%
--new-primary-800: 217, 91%, 30%
--new-primary-900: 217, 91%, 20%
--new-primary-950: 217, 91%, 10%  /* Darkest */
```

### Hardcoded Documenso Colors
```javascript
documenso: {
  DEFAULT: '#3B82F6',  // Main blue
  50:  '#EFF6FF',
  100: '#DBEAFE',
  200: '#BFDBFE',
  300: '#93C5FD',
  400: '#60A5FA',
  500: '#3B82F6',
  600: '#2563EB',
  700: '#1D4ED8',
  800: '#1E40AF',
  900: '#1E3A8A',
  950: '#172554',
}
```

## 🌈 New Gradient Backgrounds

Four new gradient utilities have been added for modern UI effects:

```javascript
bg-gradient-blue        // Main blue gradient (135deg)
bg-gradient-blue-soft   // Light blue gradient for cards
bg-gradient-blue-dark   // Dark blue gradient for headers
bg-gradient-grey-blue   // Grey to blue gradient for subtle effects
```

### Usage Examples:

```jsx
// Hero section with gradient
<div className="bg-gradient-blue text-white p-8 rounded-lg">
  <h1>Welcome to Documenso</h1>
</div>

// Soft card background
<div className="bg-gradient-blue-soft border border-blue-200 p-6 rounded-lg">
  <p>Card content</p>
</div>

// Dark header
<header className="bg-gradient-blue-dark text-white">
  <nav>...</nav>
</header>

// Subtle background
<section className="bg-gradient-grey-blue">
  <div>Content</div>
</section>
```

## 🎯 Common Use Cases

### 1. **Buttons**
```jsx
// Primary button (automatically blue)
<Button>Click Me</Button>

// Using documenso colors directly
<Button className="bg-documenso-500 hover:bg-documenso-600">
  Custom Blue
</Button>
```

### 2. **Links**
```jsx
// Primary colored link
<a href="#" className="text-primary hover:opacity-70">
  Blue Link
</a>

// Using documenso scale
<a href="#" className="text-documenso-700 hover:text-documenso-600">
  Link with specific shade
</a>
```

### 3. **Cards with Gradient**
```jsx
<div className="bg-gradient-blue-soft rounded-lg p-6 shadow-md">
  <h3 className="text-primary font-semibold">Card Title</h3>
  <p className="text-foreground">Card content goes here</p>
</div>
```

### 4. **Backgrounds**
```jsx
// Solid primary background
<div className="bg-primary text-primary-foreground">
  Content
</div>

// Gradient background
<div className="bg-gradient-blue text-white">
  Gradient Content
</div>
```

### 5. **Borders and Rings**
```jsx
// Focus rings are automatically blue
<input className="border border-input focus:ring-2 focus:ring-ring" />

// Custom blue border
<div className="border-2 border-primary">
  Bordered content
</div>
```

## 🔄 Migration from Green to Blue

If you have existing components using green colors, here's the mapping:

| Old Green Class | New Blue Class | Notes |
|----------------|----------------|-------|
| `text-documenso-700` | `text-documenso-700` | Now blue instead of green |
| `bg-documenso` | `bg-documenso` | Now blue (#3B82F6) |
| `border-primary` | `border-primary` | Automatically blue |
| `bg-primary` | `bg-primary` | Automatically blue |
| `text-primary` | `text-primary` | Automatically blue |

**No code changes needed!** The theme system automatically updates all these classes.

## 🎨 Customization Tips

### Want Different Blue Shades?

Edit [packages/ui/styles/theme.css](packages/ui/styles/theme.css):

```css
/* Change the hue (217) to adjust the blue tone:
   - 210-220: Standard blue range
   - 200-210: Cyan-ish blue
   - 220-230: Purple-ish blue
*/
--primary: 217 91% 60%;

/* Adjust saturation (91%) for intensity:
   - 50-70%: Muted/professional
   - 70-90%: Balanced
   - 90-100%: Vibrant
*/

/* Adjust lightness (60%) for brightness:
   - 40-50%: Darker
   - 55-65%: Balanced
   - 65-75%: Lighter
*/
```

### Add More Gradients

Edit [packages/tailwind-config/index.cjs](packages/tailwind-config/index.cjs):

```javascript
backgroundImage: {
  // Add your custom gradient
  'gradient-custom': 'linear-gradient(135deg, #yourColor1 0%, #yourColor2 100%)',
}
```

### Create Theme Variants

You can create color scheme variants by:

1. Adding new CSS variable sets in theme.css
2. Creating classes like `.theme-ocean`, `.theme-sky`, etc.
3. Switching themes by adding/removing classes

## 🧪 Testing the Theme

1. **Start the dev server:**
   ```bash
   npm run dev
   ```

2. **Check both modes:**
   - Light mode: Default
   - Dark mode: Toggle in the app settings

3. **Verify colors:**
   - Buttons should be blue
   - Links should be blue
   - Focus states should have blue rings
   - Cards can use gradient backgrounds

## 📁 Files Modified

1. ✅ [packages/ui/styles/theme.css](packages/ui/styles/theme.css)
   - Updated all primary color variables from green to blue
   - Changed HSL values for light and dark modes

2. ✅ [packages/tailwind-config/index.cjs](packages/tailwind-config/index.cjs)
   - Updated `documenso` color palette to blue shades
   - Added 4 new gradient background utilities

## 🎉 Result

You now have a **modern, fresh blue theme** with:
- ✨ Vibrant blue primary color
- 🌊 Smooth gradients for visual appeal
- 🌓 Full dark mode support
- 📱 Responsive and accessible
- 🎨 Easy to customize further

The theme automatically applies to all components using `bg-primary`, `text-primary`, `border-primary`, or any other primary color utilities!
