# CSAT System - Static Version

A simplified static site version of the PortSwigger CSAT feedback system.

## 🚀 Quick Deploy

This is now a static HTML file that can be deployed to any static hosting service:

### GitHub Pages
1. Push to GitHub repository
2. Go to repository Settings > Pages
3. Select source: Deploy from a branch > main
4. Your site will be available at: `https://yourusername.github.io/csat-system`

### Netlify
1. Drag and drop the `index.html` file to [netlify.com/drop](https://netlify.com/drop)
2. Or connect your GitHub repository for auto-deployment

### Vercel
1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in this directory
3. Follow the prompts

## 📝 Form Integration

To collect actual form submissions, you can integrate with:

### Option 1: Formspree (Recommended)
1. Sign up at [formspree.io](https://formspree.io)
2. Create a new form and get your form ID
3. Update line 387 in `index.html`:
   ```javascript
   const response = await fetch('https://formspree.io/f/YOUR_FORM_ID', {
   ```
4. Uncomment the Formspree integration code (lines 386-398)

### Option 2: Netlify Forms
1. Deploy to Netlify
2. Add `netlify` attribute to the form in HTML
3. Submissions will appear in your Netlify dashboard

### Option 3: Google Forms
1. Create a Google Form
2. Use the form action URL for submissions
3. Modify the JavaScript to submit to Google Forms

## 🎯 Features

- **Responsive Design**: Works on all devices
- **Smooth Interactions**: Animated rating buttons and transitions  
- **Form Validation**: Ensures required fields are filled
- **URL Parameters**: Supports `?case=123&agent=John` for pre-filling
- **Thank You Page**: Confirmation after submission

## 🔗 URL Parameters

You can pre-fill the form with URL parameters:
- `?case=CS-2024-001234` - Sets the case number
- `&agent=John Smith` - Sets the agent name

Example: `https://yoursite.com/?case=CS-123&agent=Support Team`

## 📱 Testing

Open `index.html` in your browser or use a local server:
```bash
# Python
python -m http.server 8000

# Node.js
npx http-server

# PHP
php -S localhost:8000
```

## 🎨 Customization

The CSS is embedded in the HTML file. You can customize:
- Colors (search for `#667eea` and `#764ba2`)
- Logo (replace the SVG around line 238)
- Fonts and spacing
- Form fields and validation

## 📊 Analytics

Consider adding:
- Google Analytics
- Hotjar for user behavior
- Simple analytics services

The current setup logs form data to console for testing.