# Premier Auto Website

A fully static, mobile-first website for Premier Auto - premium vehicle servicing and repairs in Corbally, serving Limerick City and County Clare.

## 🚀 Deployment to GitHub Pages

### Initial Setup

1. **Create GitHub Repository**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Premier Auto website"
   git branch -M main
   git remote add origin https://github.com/USERNAME/REPOSITORY.git
   git push -u origin main
   ```

2. **Enable GitHub Pages**
   - Go to repository Settings
   - Navigate to Pages section
   - Source: Deploy from a branch
   - Branch: main
   - Folder: / (root)
   - Save

### ⚠️ Important: Update Domain References

After deployment, you MUST update these files with your actual domain:

#### 1. Update `sitemap.xml`
Replace `https://example.com` with your GitHub Pages URL:
```xml
https://username.github.io/repository-name
```

#### 2. Update `robots.txt`
Replace the sitemap URL:
```
Sitemap: https://username.github.io/repository-name/sitemap.xml
```

#### 3. Update Canonical URLs in HTML files
In `index.html` and `contact.html`, replace:
```html
<link rel="canonical" href="https://example.com/">
```
With:
```html
<link rel="canonical" href="https://username.github.io/repository-name/">
```

## 📞 Business Information Updates

### Contact Details
Current settings in the code:
- **Phone**: 085 222 2522
- **WhatsApp**: +353 85 222 2522
- **Address**: 
  ```
  MCJF+X3 Thomond Village, County Clare
  Gillogue Office Park, Gilloge
  Corbally, Co. Clare, V94 EYK6
  ```

### Opening Hours
Default placeholder hours (update as needed):
- Monday - Friday: 9:00 AM - 6:00 PM
- Saturday: By appointment
- Sunday: Closed

### To Update Business Information:
1. Search for phone numbers in all HTML files
2. Update address in footer and contact sections
3. Modify opening hours in footer and contact page
4. Update structured data (JSON-LD) in head sections

## 🎨 Logo and Branding

### Logo Requirements
- Main logo file should be named `assets/logo.png`
- Use the provided logo to extract color palette:
  - Primary Orange: `#FF6B35`
  - Dark Background: `#1A1A1A`
  - Text Light: `#E0E0E0`

### Icon Generation
Follow instructions in `assets/CREATE_ICONS.md` to generate:
- favicon.ico
- favicon-16x16.png
- favicon-32x32.png
- apple-touch-icon.png
- icon-192.png
- icon-512.png

## 📱 Features

### ✅ Included
- Mobile-first responsive design
- WhatsApp deep linking
- Click-to-call functionality
- Floating WhatsApp button
- Smooth scrolling navigation
- Copy address functionality
- SEO optimization with structured data
- PWA manifest
- Premium automotive styling

### ❌ Excluded (As Requested)
- No contact forms
- No email integration
- No Formspree or form submissions
- No fake reviews or ratings

## 🔍 SEO Features

- Proper meta tags for all pages
- Open Graph and Twitter card support
- Structured data (JSON-LD) for AutoRepair business
- XML sitemap
- robots.txt
- Canonical URLs
- Service area optimization for local SEO

## 📂 File Structure

```
/
├── index.html              # Homepage
├── contact.html            # Contact page  
├── 404.html               # Error page
├── robots.txt             # Search engine instructions
├── sitemap.xml            # XML sitemap
├── manifest.json          # PWA manifest
├── README.md              # This file
│
└── assets/
    ├── logo.png           # Main logo (REQUIRED - add your logo)
    ├── styles.css         # All CSS styles
    ├── main.js           # JavaScript functionality
    ├── favicon.ico       # Browser favicon
    ├── favicon-16x16.png # 16x16 favicon
    ├── favicon-32x32.png # 32x32 favicon
    ├── apple-touch-icon.png # iOS icon
    ├── icon-192.png      # Android PWA icon
    ├── icon-512.png      # PWA splash screen icon
    ├── favicon.svg       # SVG fallback
    ├── logo.svg          # SVG logo fallback
    └── CREATE_ICONS.md   # Icon generation instructions
```

## 🛠️ Technical Details

### Browser Support
- All modern browsers
- IE11+ (graceful degradation)
- iOS Safari 10+
- Android Chrome 4.4+

### Performance
- No external dependencies
- Optimized CSS with CSS Grid and Flexbox
- Efficient JavaScript (vanilla, no frameworks)
- Minimal asset loading

### Accessibility
- ARIA labels and roles
- Keyboard navigation support
- Screen reader compatibility
- Respects `prefers-reduced-motion`
- High contrast design

## 🔧 Customization

### Colors (CSS Variables)
```css
:root {
    --primary-orange: #FF6B35;
    --primary-hover: #E55A28;
    --dark-bg: #1A1A1A;
    --darker-bg: #0F0F0F;
    --text-light: #E0E0E0;
    --text-muted: #A0A0A0;
    --accent-silver: #B8B8B8;
}
```

### Typography
- System fonts: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto
- Fluid typography using clamp()
- Responsive font sizes

## 📞 Support

For technical issues with the website code:
- Review browser console for JavaScript errors
- Ensure all file paths are relative
- Verify icon files are properly generated

For business inquiries:
- **Phone**: [085 222 2522](tel:+353852222522)
- **WhatsApp**: [Message Premier Auto](https://wa.me/353852222522)

---

**Premier Auto** - Premium Vehicle Servicing & Repairs in Corbally  
Serving Limerick City and County Clare with honest, quality automotive service.