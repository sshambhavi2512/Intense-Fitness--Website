# Intense Fitness Website

A modern, fully responsive gym website with stunning animations and motion graphics.

## 🌟 Features

### Pages
- **Home Page** - Hero slider with 3 rotating slides, features section, programs, and statistics
- **About Us** - Mission, vision, values, and team members
- **Gallery** - Filterable image gallery with categories (Equipment, Classes, Facilities, Members)
- **Contact** - Contact form, FAQ accordion, and contact information

### Design Features
✨ **Animations & Motion Graphics**
- Smooth hero slider with auto-play and manual controls
- Fade-in animations on page load
- Slide-in animations for content sections
- Hover effects on all interactive elements
- Parallax scrolling background
- Animated statistics counter
- Page transition effects
- Ripple effects on buttons
- Custom cursor effect (desktop only)

📱 **Responsive Design**
- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (320px - 767px)
- iOS compatible
- Android compatible

🎨 **Modern UI/UX**
- Dark theme with orange accent colors
- Smooth transitions throughout
- Intuitive navigation with hamburger menu on mobile
- Sticky navigation bar
- Interactive gallery filters
- FAQ accordion
- Contact form with validation
- Social media integration

## 🚀 Getting Started

### Installation
1. Extract the files to your desired location
2. Open `index.html` in your web browser

### File Structure
```
Intense Fitness Website/
│
├── index.html          # Home page
├── about.html          # About Us page
├── gallery.html        # Gallery page
├── contact.html        # Contact page
├── README.md           # This file
│
├── css/
│   └── style.css       # Main stylesheet with animations
│
└── js/
    └── script.js       # JavaScript for interactivity
```

## 🎯 Key Features Breakdown

### Home Page
- **Hero Slider**: Auto-rotating 3-slide carousel with manual navigation
- **Features Section**: Highlights of gym benefits with animated cards
- **Programs Section**: Available workout programs
- **Statistics**: Animated counters showing gym achievements
- **Call-to-Action Buttons**: Direct links to contact/join

### About Page
- **Mission & Vision**: Company values and goals
- **Core Values**: Four key principles with icons
- **Team Section**: Trainer profiles with social links
- **Call-to-Action**: Join now section

### Gallery Page
- **Filter System**: Filter images by category (All, Equipment, Classes, Facilities, Members)
- **Image Grid**: Responsive grid layout
- **Hover Effects**: Beautiful overlay on image hover
- **Modal View**: Click to expand images (placeholder for now)

### Contact Page
- **Contact Form**: Fully functional form with validation
- **Contact Information**: Address, phone, email, hours
- **Social Media Links**: Quick access to social platforms
- **FAQ Section**: Accordion-style frequently asked questions
- **Map Section**: Placeholder for Google Maps integration

## 🛠️ Customization Guide

### Colors
Edit the CSS variables in `css/style.css`:
```css
:root {
    --primary-color: #ff4500;      /* Main orange */
    --secondary-color: #1a1a1a;    /* Dark background */
    --accent-color: #ffa500;       /* Light orange */
    --text-color: #ffffff;         /* White text */
}
```

### Content
- Edit HTML files to change text content
- Replace placeholder images in the background URLs
- Update contact information in all pages
- Modify social media links

### Animations
- Adjust animation timing in `css/style.css`
- Modify slider speed in `js/script.js` (line 48: `5000` = 5 seconds)
- Enable/disable cursor effect (line 281 in `js/script.js`)

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: 320px - 767px

## 🌐 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🎨 Adding Real Images

To add real gym images:

1. Create an `images` folder in the root directory
2. Add your images (recommended: JPG/PNG, optimized for web)
3. Replace the SVG placeholders in HTML/CSS with your image paths:

```html
<!-- Example: Replace placeholder -->
<img src="images/gym-photo.jpg" alt="Gym Interior">
```

```css
/* Example: Replace background in CSS */
.slide:nth-child(1) {
    background: linear-gradient(...), url('../images/hero-1.jpg');
}
```

## 🔧 Future Enhancements

Consider adding:
- [ ] Real image assets
- [ ] Backend integration for contact form
- [ ] Google Maps API integration
- [ ] Blog section
- [ ] Membership pricing page
- [ ] Online class booking system
- [ ] Member login portal
- [ ] Video backgrounds
- [ ] Testimonials slider

## 📝 Notes

- All placeholder images are currently SVG/CSS-based
- Contact form shows success message but doesn't actually send emails (needs backend)
- Gallery modal is ready for actual images
- All animations are optimized for performance
- Uses Font Awesome 6.4.0 for icons (CDN)

## 🤝 Support

For any modifications or questions about the website, refer to:
- HTML files for structure
- `css/style.css` for styling and animations
- `js/script.js` for interactive functionality

## 📜 License

This is a custom website design for Intense Fitness. All rights reserved.

---

**Built with ❤️ for Intense Fitness**

*Transform Your Body, Transform Your Life*

