# Emma&Cav - Bespoke Private Catering Website

A professional, magazine-style website for Emma&Cav catering company. Elegant, responsive, and fully interactive single-page application inspired by high-end editorial design.

## Features

### Design
- **Magazine-style layout** with generous white space and elegant typography
- **Color Scheme**: White (#FFFFFF), Black (#0A0A0A), Gold (#D4AF37)
- **Typography**: Cormorant Garamond (headings) & Montserrat (body text)
- **Responsive design** for all devices (desktop, tablet, mobile)

### Interactive Elements
- Fixed navigation bar with scroll effects
- Mobile-responsive hamburger menu
- Smooth scroll animations and section transitions
- Hover effects on cards, gallery items, and buttons
- Form validation and submission handling
- Parallax effects and ornamental backgrounds

### Sections
1. **Hero** - Full-screen introduction with call-to-action buttons
2. **Services** - 4 service cards with icons and descriptions
3. **Quote** - Inspirational quote section with dark background
4. **About** - Two-column layout with image and company story
5. **Values** - "What Sets Us Apart" section with 3 value propositions
6. **Gallery** - Responsive grid of event photos with hover captions
7. **CTA** - Call-to-action section encouraging engagement
8. **Contact** - Contact form and information with social links
9. **Footer** - Navigation links and copyright information

## File Structure

```
emma-calv-website/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # All styling and animations
├── js/
│   └── script.js       # Interactive features and functionality
├── images/             # Image assets folder
└── README.md           # This file
```

## Getting Started

### 1. Open the Website
Simply open `index.html` in any modern web browser:
- Chrome (recommended)
- Firefox
- Safari
- Edge

### 2. Customization

#### Replace Images
The website currently uses Unsplash placeholder images. Replace them with your own:
- Add your images to the `images/` folder
- Update image sources in `index.html`
- Recommended image sizes:
  - Hero: 1920x1080px
  - About section: 800x1000px
  - Gallery items: 600x600px (square)

#### Update Content
All content is in `index.html`:
- **Company name**: Search for "Emma&Cav" and replace
- **Contact details**: Update in the Contact section (lines 400+)
- **Services**: Modify service cards (lines 90-130)
- **About text**: Edit in the About section (lines 180-200)

#### Customize Colors
Update color variables in `css/styles.css` (lines 12-18):
```css
:root {
    --color-white: #FFFFFF;
    --color-black: #0A0A0A;
    --color-gold: #D4AF37;
    /* Add or modify colors here */
}
```

#### Change Fonts
Fonts are loaded from Google Fonts in `index.html` (line 11).
To use different fonts:
1. Get new font link from [Google Fonts](https://fonts.google.com/)
2. Replace the link in `<head>` section
3. Update font variables in `css/styles.css`

### 3. Form Setup
The contact form currently displays a success message. To connect it to a backend:

**Option 1: Email Service (FormSpree)**
1. Sign up at [FormSpree.io](https://formspree.io/)
2. Update form action in `index.html`:
   ```html
   <form action="https://formspree.io/f/YOUR_ID" method="POST">
   ```

**Option 2: Custom Backend**
Modify form submission handler in `js/script.js` (line 120) to send data to your server.

**Option 3: Email Integration (EmailJS)**
1. Sign up at [EmailJS.com](https://www.emailjs.com/)
2. Follow their integration guide
3. Update the form handler in `js/script.js`

## Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Features
- Lazy loading for images
- CSS animations with hardware acceleration
- Throttled scroll event listeners
- Optimized asset loading
- Minimal JavaScript footprint

## Accessibility
- Semantic HTML5 elements
- ARIA labels for interactive elements
- Keyboard navigation support
- Focus states for all interactive elements
- Screen reader friendly

## Customization Guide

### Adding New Sections
1. Add HTML section in `index.html`
2. Add corresponding styles in `css/styles.css`
3. Add fade-in animation class: `class="fade-in-up"`
4. Update navigation in `index.html` if needed

### Changing Animation Speed
Modify transition timing in `css/styles.css`:
```css
--transition-smooth: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
```

### Adding More Gallery Items
Copy a gallery item in `index.html` (around line 280) and paste with new image:
```html
<div class="gallery-item fade-in-up">
    <img src="your-image.jpg" alt="Description">
    <div class="gallery-overlay">
        <div class="gallery-caption">
            <h3>Event Name</h3>
            <p>Event description</p>
        </div>
    </div>
</div>
```

## Social Media Integration
Update social media links in the Contact section (line 450+):
- Replace `href="#"` with actual social media URLs
- Facebook: `https://facebook.com/yourpage`
- Instagram: `https://instagram.com/yourhandle`
- LinkedIn: `https://linkedin.com/company/yourcompany`

## SEO Optimization
Update meta tags in `index.html` `<head>`:
```html
<meta name="description" content="Your description">
<meta name="keywords" content="catering, events, private chef">
<meta property="og:title" content="Emma&Cav Catering">
<meta property="og:image" content="your-preview-image.jpg">
```

## Deployment

### Option 1: GitHub Pages
1. Create GitHub repository
2. Push code to repository
3. Enable GitHub Pages in repository settings
4. Access via `username.github.io/repository-name`

### Option 2: Netlify (Recommended)
1. Create account at [Netlify.com](https://www.netlify.com/)
2. Drag and drop the `emma-calv-website` folder
3. Get instant live URL
4. Custom domain available

### Option 3: Traditional Hosting
1. Upload all files to your hosting via FTP
2. Ensure `index.html` is in the root directory
3. Maintain folder structure

## Support & Credits
- Design inspiration: Duvall Events
- Fonts: Google Fonts (Cormorant Garamond, Montserrat)
- Images: Unsplash (placeholder images)
- Icons: Custom SVG icons

## License
This project is created for Emma&Cav. All rights reserved.

## Contact
For technical support or customization requests, please contact your web developer.

---

**Built with ❤️ for Emma&Cav - Bespoke Private Catering**
