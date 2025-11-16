# Jessica Shakya - Portfolio Website

A professional, modern, and responsive portfolio website showcasing Jessica Shakya's expertise in Forestry, Environmental Science, and Conservation.

## 🌲 Features

- **Modern & Professional Design**: Clean, nature-inspired aesthetic with earth tones
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Smooth Animations**: Engaging scroll animations and transitions
- **Interactive Elements**: Dynamic navigation, hover effects, and smooth scrolling
- **Comprehensive Sections**:
  - Hero section with call-to-action
  - About Me with key statistics
  - Education details
  - Skills & Expertise (Technical, Field, and Creative)
  - Research & Field Experience timeline
  - Awards & Recognition
  - Certifications & Trainings
  - Publications
  - Contact form

## 🚀 Quick Start

### Option 1: Direct File Opening
1. Download all files to a local directory
2. Open `index.html` in your web browser

### Option 2: Local Development Server

#### Using Python:
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

#### Using Node.js (http-server):
```bash
# Install http-server globally
npm install -g http-server

# Run server
http-server
```

#### Using VS Code Live Server:
1. Install "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

Then visit `http://localhost:8000` (or the port shown) in your browser.

## 📁 File Structure

```
portfolio/
│
├── index.html          # Main HTML structure
├── styles.css          # All styling and responsive design
├── script.js           # Interactive functionality and animations
└── README.md           # This file
```

## 🎨 Customization

### Changing Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #2d5016;
    --accent-color: #8fbc5a;
    /* Modify other colors as needed */
}
```

### Adding Your Photo
Replace the placeholder in the About section:
```html
<div class="image-placeholder">
    <i class="fas fa-user"></i>
</div>
```
With:
```html
<img src="path-to-your-photo.jpg" alt="Jessica Shakya">
```

### Updating Contact Information
Edit the contact section in `index.html`:
- Email: Update `mailto:` link and display text
- Phone: Update `tel:` link and display text
- LinkedIn: Add your LinkedIn profile URL

### Modifying Content
All content is in `index.html`. Simply edit the text within the HTML tags to update:
- Professional summary
- Experience details
- Skills
- Awards
- Publications
- etc.

## 🌐 Deployment

### GitHub Pages (Free)
1. Create a GitHub repository
2. Upload all files
3. Go to Settings → Pages
4. Select main branch as source
5. Your site will be live at `https://yourusername.github.io/repository-name`

### Netlify (Free)
1. Sign up at [netlify.com](https://www.netlify.com)
2. Drag and drop your project folder
3. Your site will be live instantly

### Vercel (Free)
1. Sign up at [vercel.com](https://vercel.com)
2. Import your project from GitHub or upload directly
3. Deploy with one click

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🔧 Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript (Vanilla)**: No frameworks, pure JS for optimal performance
- **Font Awesome**: Icon library (CDN)

## ✨ Key Features Explained

### Responsive Navigation
- Desktop: Horizontal menu bar
- Mobile: Hamburger menu with slide-in effect
- Active link highlighting based on scroll position

### Smooth Scroll Animations
- Elements fade in as you scroll down
- Timeline items animate sequentially
- Statistics counter animation

### Contact Form
- Client-side validation
- Opens default email client with pre-filled information
- Visual feedback on form interaction

### Back to Top Button
- Appears after scrolling down
- Smooth scroll to top functionality
- Hover effects

### Parallax Effect
- Hero background moves at different speed for depth

## 📧 Contact Form Setup

The contact form currently uses `mailto:` which opens the user's default email client. For a production website, consider:

1. **EmailJS** (Recommended for static sites)
   - Free tier available
   - No backend required
   - Easy integration

2. **Formspree**
   - Simple form backend
   - Free tier available
   - Just add action URL to form

3. **Backend Solution**
   - Node.js with Nodemailer
   - PHP mail function
   - Custom API

## 🎯 SEO Optimization

To improve SEO:

1. Add meta description in `<head>`:
```html
<meta name="description" content="Jessica Shakya - Forestry Professional and Environmental Researcher specializing in sustainable forest management and conservation">
```

2. Add Open Graph tags for social sharing:
```html
<meta property="og:title" content="Jessica Shakya - Forestry Professional">
<meta property="og:description" content="Portfolio of Jessica Shakya">
<meta property="og:image" content="path-to-image.jpg">
```

3. Add structured data (JSON-LD) for better search results

## 📸 Adding Images

To enhance the portfolio, consider adding:
1. Professional headshot in About section
2. Field work photos in Experience section
3. Certificate images in Certifications section
4. Project photos throughout

## 🔒 Security Notes

- No sensitive data is stored client-side
- Contact form doesn't store any information
- Consider adding HTTPS if deploying (most free hosting provides this)

## 📝 License

Feel free to use this template for your own portfolio. Attribution is appreciated but not required.

## 🤝 Support

For questions or issues:
- Email: jessicashakya340@gmail.com
- Phone: +977-9862712437

---

**Built with ❤️ and 🌲 for Jessica Shakya**

*Last Updated: November 2025*

