# Sherla Sadwik - Professional Portfolio Website

A modern, advanced, and fully responsive portfolio website built with HTML5, CSS3, and JavaScript featuring smooth animations, interactive elements, and professional design.

## 🌟 Features

### Design & Styling
- **Modern Gradient Design**: Beautiful gradient backgrounds with smooth transitions
- **Advanced Animations**: 
  - Fade-in animations on page load
  - Floating avatar with smooth motion
  - Pulse animations on timeline markers
  - Hover effects on all interactive elements
  - Scroll-triggered animations
  - Parallax effects

### Responsiveness
- Fully responsive design that works on all devices
- Mobile-first approach with hamburger menu
- Tablet, mobile, and desktop optimized views
- Touch-friendly navigation

### Sections
1. **Navigation Bar** - Fixed header with smooth scroll links and mobile menu
2. **Hero Section** - Eye-catching introduction with animated buttons
3. **About Section** - Personal introduction with skills grid and statistics
4. **Education Timeline** - Interactive educational background with animations
5. **Projects Showcase** - Featured projects with hover effects
6. **Contact Section** - Multiple contact methods and contact form
7. **Footer** - Professional footer with links and social media

### Interactive Features
- Smooth scroll navigation
- Mobile hamburger menu with animations
- Contact form with validation
- Active navigation link highlighting while scrolling
- Scroll-reveal animations for sections
- Counter animations for statistics
- Parallax scrolling effect in hero section
- Floating background stars with twinkling animation

## 📋 Content Included

### Personal Information
- **Name**: Sherla Sadwik
- **Email**: sherlasadwik@gmail.com
- **Phone**: +91 9700139388
- **Current Status**: BTech Student (2nd Year) at SR University

### Education
- **BTech** - SR University (2nd Year - Expected 2027)
- **Intermediate** - SR Prime Junior College (65.7%)
- **SSC** - Wisdom High School (8.0 GPA)

### Skills
- Web Development
- Databases
- Programming
- Problem Solving

## 🚀 How to Use

1. **Extract the files** to your desired location
2. **Open `index.html`** in your web browser
3. The portfolio is ready to use!

### File Structure
```
Portfolio/
├── index.html      (Main HTML file)
├── styles.css      (Styling and animations)
├── script.js       (Interactive features)
└── README.md       (This file)
```

## 🎨 Customization Guide

### Change Colors
Edit the CSS variables in `styles.css` (lines 7-15):
```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #ec4899;
    --accent-color: #06b6d4;
    /* Add more colors as needed */
}
```

### Update Personal Information
1. Edit the name in `index.html` (lines 31, 51, 143, 281)
2. Update email in contact section (lines 218)
3. Update phone number in contact section (lines 223)
4. Modify education details in education timeline (lines 127-152)

### Add More Projects
Add new project cards in the projects section by duplicating the `.project-card` div and updating content.

### Modify Skills
Edit the skills grid in the About section to add/remove skill categories.

## 🔧 Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with variables, gradients, and animations
- **JavaScript (Vanilla)** - Interactive features without dependencies
- **Font Awesome** - Icon library for professional icons

## ✨ Animation Details

### Animations Included
- `slideDown` - Navigation slide down on load
- `fadeInUp` - Elements fade in and slide up
- `float` - Avatar floating effect
- `bounce` - Scroll down indicator bouncing
- `gradientShift` - Background gradient subtle movement
- `pulse` - Timeline marker pulsing effect
- `twinkle` - Background stars twinkling
- `scaleIn` - Project cards scaling in
- `slideInLeft` - Left side elements sliding in
- `slideInRight` - Right side elements sliding in

All animations use smooth easing functions for professional appearance.

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Android)

## 🔐 Security Features

- No external dependencies required (except Font Awesome icons)
- Secure mailto form handling
- Clean, maintainable code

## 📧 Contact Integration

The contact form uses `mailto:` links to open the default email client. To collect form data on a backend, integrate with services like:
- FormSubmit
- Netlify Forms
- Firebase
- Custom backend API

## 🎯 Performance

- Optimized animations using CSS transforms and opacity
- Lazy loading via Intersection Observer
- Minimal JavaScript for faster load times
- Efficient use of CSS gradients and shadows

## 📄 License

This portfolio template is free to use and customize for personal use.

## 💡 Tips for Best Results

1. Replace the Font Awesome user icon with a real photo for avatar
2. Add actual project links in project cards
3. Update social media links in footer
4. Test on mobile devices before deployment
5. Consider adding a backend for form submissions
6. Deploy to GitHub Pages, Netlify, or Vercel for free hosting

## 🚀 Deployment

### Deploy to GitHub Pages
1. Push files to GitHub repository
2. Go to Settings → Pages
3. Select main branch as source
4. Site goes live at `username.github.io/portfolio`

### Deploy to Netlify
1. Drag and drop the folder to netlify.com
2. Get instant deployment

### Deploy to Vercel
1. Connect your GitHub repository
2. Automatic deployment on every push

---

**Created with ❤️ for Sherla Sadwik**
**Last Updated: February 2026**
