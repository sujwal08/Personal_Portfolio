# Sujwal Khadka - Portfolio Website

A modern, responsive portfolio website showcasing your skills, projects, and experiences as a BSIT student and software developer.

## 🎨 Features

- **Modern Design**: Clean, professional aesthetic with distinctive typography (Epilogue + JetBrains Mono)
- **Dark/Light Theme**: Toggle between themes with persistent storage
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Smooth Animations**: Scroll-triggered reveals, hover effects, and micro-interactions
- **Interactive Elements**: Animated statistics, project cards with tilt effect, typing animations
- **Contact Form**: Ready-to-integrate contact functionality
- **SEO Optimized**: Semantic HTML and meta tags

## 📁 Files Included

- `index.html` - Main HTML structure
- `styles.css` - Complete styling with CSS variables for theming
- `script.js` - Interactive features and animations

## 🚀 Quick Start

### Local Development

1. Download all three files to a folder
2. Open `index.html` in your browser
3. That's it! No build process needed.

## 🌐 Deployment Options

### Option 1: GitHub Pages (Recommended - FREE)

1. **Create a GitHub Repository**
   ```bash
   # Initialize git in your portfolio folder
   git init
   git add .
   git commit -m "Initial portfolio commit"
   ```

2. **Push to GitHub**
   ```bash
   # Create a new repository on GitHub (e.g., username.github.io)
   git remote add origin https://github.com/sujwal08/sujwal08.github.io.git
   git branch -M main
   git push -u origin main
   ```

3. **Enable GitHub Pages**
   - Go to repository Settings → Pages
   - Source: Deploy from branch → main → root
   - Save and wait 1-2 minutes
   - Your site will be live at: `https://sujwal08.github.io`

### Option 2: Netlify (Also FREE)

1. Go to [netlify.com](https://www.netlify.com/)
2. Sign up with GitHub
3. Drag and drop your portfolio folder
4. Get instant HTTPS URL: `your-name.netlify.app`
5. Optional: Add custom domain

### Option 3: Vercel

1. Go to [vercel.com](https://vercel.com/)
2. Import GitHub repository
3. Deploy with one click
4. Live at: `your-portfolio.vercel.app`

## 🔧 Customization Guide

### Update Your Information

1. **Personal Details** (index.html):
   - Update email, phone, location in Hero and Contact sections
   - Add your actual GitHub repository links to projects
   - Update LinkedIn URL to your profile

2. **Projects**:
   - Add GitHub links: Replace `https://github.com/sujwal08` with actual repo URLs
   - Add live demo links when projects are deployed
   - Add project screenshots (optional)

3. **Skills**:
   - Add/remove skills based on your expertise
   - Update skill categories as you learn more

### Add Project Images

Replace the gradient backgrounds with actual project screenshots:

```html
<!-- In project-card, replace this: -->
<div class="project-image">
    <div class="project-overlay">
        <i class="fas fa-school"></i>
    </div>
</div>

<!-- With this: -->
<div class="project-image">
    <img src="path/to/your/screenshot.png" alt="Project Name">
</div>
```

Then add this CSS:
```css
.project-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}
```

### Change Color Scheme

Edit CSS variables in `styles.css`:

```css
:root {
    --color-primary: #00D9FF;      /* Your main color */
    --color-secondary: #FF3D71;    /* Accent color */
    --color-accent: #FFD93D;       /* Highlight color */
}
```

### Connect Contact Form

To make the contact form functional, integrate with:

1. **FormSpree** (Easiest):
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```

2. **EmailJS**:
   ```javascript
   // Add EmailJS library and configure in script.js
   emailjs.send("service_id", "template_id", formData)
   ```

3. **Netlify Forms**:
   ```html
   <form name="contact" method="POST" data-netlify="true">
   ```

## 📱 Resume Integration

### Add Download Resume Button

1. Create a PDF of your CV (you can use the uploaded PDF)
2. Add it to your project folder as `Sujwal_Khadka_Resume.pdf`
3. The "Download Resume" button already exists in the hero section
4. Update the link:

```html
<a href="./Sujwal_Khadka_Resume.pdf" download class="btn btn-secondary">
    <span>Download Resume</span>
    <i class="fas fa-download"></i>
</a>
```

## 🎯 Optional Improvements

### 1. Add Blog Section
Create a `/blog` folder and add a blog page to share technical articles.

### 2. Project Screenshots
Add actual screenshots of your projects for better visual appeal.

### 3. Google Analytics
Track visitors:
```html
<!-- Add before </head> -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
```

### 4. Add Testimonials Section
If you have recommendations from professors or team members.

### 5. Integrate GitHub API
Show live GitHub stats:
```javascript
fetch('https://api.github.com/users/sujwal08')
    .then(res => res.json())
    .then(data => {
        // Update stats with real GitHub data
    });
```

### 6. Add a Certificate Section
Showcase any certifications or awards you've earned.

### 7. Implement Loading Animation
Add a pre-loader for better first impression:

```html
<div class="loader">
    <div class="spinner"></div>
</div>
```

### 8. Add Open Graph Tags
Better social media sharing:
```html
<meta property="og:title" content="Sujwal Khadka - Software Developer">
<meta property="og:description" content="BSIT Student specializing in Web Development and Machine Learning">
<meta property="og:image" content="path/to/preview-image.png">
```

## 🐛 Troubleshooting

### Icons not showing?
Make sure you have internet connection (Font Awesome is loaded from CDN)

### Theme not persisting?
Clear browser cache and try again

### Form not submitting?
Check console for errors and ensure you've set up a backend service

## 📈 SEO Checklist

- [ ] Add custom favicon
- [ ] Create sitemap.xml
- [ ] Add robots.txt
- [ ] Optimize images (compress to WebP)
- [ ] Add meta descriptions
- [ ] Submit to Google Search Console
- [ ] Get backlinks from LinkedIn and GitHub

## 🔒 Security Best Practices

- Never commit sensitive API keys
- Use environment variables for backend services
- Implement rate limiting on contact form
- Add CAPTCHA to prevent spam

## 📊 Performance Tips

- Compress images (use TinyPNG or Squoosh)
- Minify CSS/JS for production
- Enable caching headers
- Use lazy loading for images
- Consider using a CDN

## 🎓 Learning Resources

- [MDN Web Docs](https://developer.mozilla.org/)
- [CSS-Tricks](https://css-tricks.com/)
- [JavaScript.info](https://javascript.info/)
- [Web.dev](https://web.dev/)

## 📞 Support

If you encounter any issues or need help customizing:
- Check browser console for errors
- Validate HTML: [W3C Validator](https://validator.w3.org/)
- Test responsiveness: Chrome DevTools

## 📝 License

Free to use and modify for personal portfolio purposes.

---

**Built with ❤️ by Sujwal Khadka**

Good luck with your portfolio and internship search! 🚀
