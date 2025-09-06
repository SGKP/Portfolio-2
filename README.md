# Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript.

## Features

- ✨ Modern and clean design
- 📱 Fully responsive layout
- 🎨 Smooth animations and transitions
- 📧 Contact form functionality
- 🚀 Fast loading and optimized
- 🎯 SEO-friendly structure
- 🌙 Dark theme support (optional)
- 📊 Animated statistics counters
- 💼 Project showcase with modal views
- 📍 Smooth scrolling navigation

## Sections

1. **Hero Section** - Introduction and call-to-action
2. **About** - Personal information and statistics
3. **Skills** - Technical skills organized by category
4. **Experience** - Work experience timeline
5. **Projects** - Featured projects showcase
6. **Education** - Educational background and certifications
7. **Contact** - Contact form and information

## Customization Guide

### 1. Personal Information

Edit the following in `index.html`:

- **Name**: Replace "Your Name" throughout the file
- **Title**: Update "Full Stack Developer & Software Engineer"
- **Description**: Modify the hero description and about section
- **Contact Info**: Update email, phone, and location in the contact section
- **Social Links**: Add your LinkedIn, GitHub, Twitter, and email links

### 2. Skills Section

Update the skills in the `#skills` section:

```html
<div class="skill-category">
    <h3>Frontend</h3>
    <div class="skills-list">
        <span class="skill-item">Your Skills Here</span>
        <!-- Add more skills -->
    </div>
</div>
```

### 3. Experience Section

Modify the timeline items in the `#experience` section:

```html
<div class="timeline-item">
    <div class="timeline-date">2023 - Present</div>
    <div class="timeline-content">
        <h3>Your Job Title</h3>
        <h4>Company Name</h4>
        <p>Job description...</p>
        <ul>
            <li>Achievement 1</li>
            <li>Achievement 2</li>
        </ul>
    </div>
</div>
```

### 4. Projects Section

Update project cards in the `#projects` section:

```html
<div class="project-card">
    <div class="project-image">
        <!-- Add your project image or keep placeholder -->
    </div>
    <div class="project-content">
        <h3>Project Name</h3>
        <p>Project description...</p>
        <div class="project-tech">
            <span class="tech-tag">Technology 1</span>
            <span class="tech-tag">Technology 2</span>
        </div>
        <div class="project-links">
            <a href="your-live-demo-url" class="project-link">Live Demo</a>
            <a href="your-github-url" class="project-link">GitHub</a>
        </div>
    </div>
</div>
```

### 5. Education Section

Update education items in the `#education` section:

```html
<div class="education-item">
    <div class="education-icon">
        <i class="fas fa-graduation-cap"></i>
    </div>
    <div class="education-content">
        <h3>Degree Name</h3>
        <h4>Field of Study</h4>
        <p class="education-institution">Institution Name</p>
        <p class="education-year">Year</p>
        <p class="education-grade">Grade/CGPA</p>
    </div>
</div>
```

### 6. Adding Your Photo

Replace the placeholder in the hero section:

```html
<!-- Replace this: -->
<div class="image-placeholder">
    <i class="fas fa-user"></i>
</div>

<!-- With this: -->
<img src="path-to-your-photo.jpg" alt="Your Name" style="width: 300px; height: 300px; border-radius: 50%; object-fit: cover;">
```

### 7. Project Images

Replace project placeholders:

```html
<!-- Replace this: -->
<div class="image-placeholder">
    <i class="fas fa-laptop-code"></i>
</div>

<!-- With this: -->
<img src="path-to-project-image.jpg" alt="Project Name" style="width: 100%; height: 200px; object-fit: cover;">
```

### 8. Color Customization

Modify colors in `styles.css` by changing the CSS variables:

```css
:root {
    --primary-color: #2563eb;      /* Main brand color */
    --secondary-color: #1e40af;    /* Secondary brand color */
    --accent-color: #f59e0b;       /* Accent color */
    --text-primary: #1f2937;       /* Main text color */
    --text-secondary: #6b7280;     /* Secondary text color */
}
```

### 9. Adding More Sections

To add a new section, follow this structure:

```html
<section id="new-section" class="new-section">
    <div class="container">
        <h2 class="section-title">Section Title</h2>
        <!-- Your content here -->
    </div>
</section>
```

Don't forget to add the navigation link:

```html
<a href="#new-section" class="nav-link">New Section</a>
```

## File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styles
├── script.js           # JavaScript functionality
└── README.md          # This file
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance Tips

1. Optimize images before adding them
2. Use WebP format for better compression
3. Minify CSS and JavaScript for production
4. Add lazy loading for images
5. Use a CDN for external libraries

## Deployment

You can deploy this portfolio to:

- **GitHub Pages**: Push to a GitHub repository and enable Pages
- **Netlify**: Drag and drop the folder to Netlify
- **Vercel**: Connect your GitHub repository
- **Firebase Hosting**: Use Firebase CLI to deploy

## Contact Form Integration

The contact form currently shows a success message. To make it functional:

1. **Netlify Forms**: Add `netlify` attribute to the form
2. **Formspree**: Use Formspree service for form handling
3. **EmailJS**: Integrate EmailJS for client-side email sending
4. **Backend**: Create your own backend with Node.js/PHP

## License

This project is open source and available under the [MIT License](LICENSE).

---

**Need Help?**

If you need assistance customizing your portfolio, feel free to:
1. Check the comments in the code
2. Refer to this README
3. Search for HTML/CSS/JavaScript tutorials online
4. Ask for help in developer communities

**Good luck with your portfolio! 🚀**
