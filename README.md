# Abdullah Tammam - Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, Bootstrap 5, and vanilla JavaScript. This is a static website perfect for GitHub Pages hosting.

## 🚀 Live Demo

**GitHub Pages**: [https://tammamxx.github.io/Portfolio/](https://tammamxx.github.io/Portfolio/)

## ✨ Features

- **Modern Design**: Clean, professional design with light/dark theme toggle
- **Fully Responsive**: Mobile-first design that works on all devices
- **Interactive Elements**: Smooth animations, typing effect, and hover effects
- **Theme Toggle**: Dark/light mode with localStorage persistence
- **Smooth Scrolling**: Smooth navigation between sections
- **Particle Effects**: Animated background particles in hero section
- **No Dependencies**: Pure HTML, CSS, Bootstrap 5, and vanilla JavaScript

## 🛠️ Tech Stack

- **HTML5**: Semantic markup
- **CSS3**: Custom styles and animations
- **Bootstrap 5**: Responsive framework and components
- **Vanilla JavaScript**: Interactive functionality
- **Bootstrap Icons**: Icon library

## 📁 Project Structure

```
Portfolio/
├── index.html              # Main HTML file
├── style.css              # Custom CSS styles
├── script.js              # JavaScript functionality
├── README.md              # Project documentation
└── assets/                # Static assets
    ├── cv.pdf            # Resume/CV file
    └── projects/          # Project screenshots
        ├── calculator.jpg
        ├── signup.jpg
        └── theme-toggle.jpg
```

## 🚀 Quick Start

### Option 1: Local Development

1. **Clone or download** this repository
2. **Open `index.html`** in your web browser
3. **That's it!** No build process required

### Option 2: GitHub Pages Deployment

1. **Fork this repository** or create a new one
2. **Upload all files** to your repository
3. **Enable GitHub Pages** in repository settings:
   - Go to Settings → Pages
   - Source: "Deploy from a branch"
   - Branch: "main" (or "master")
   - Folder: "/ (root)"
4. **Your site will be live** at `https://yourusername.github.io/Portfolio/`

## 📱 Sections

### 1. Hero Section

- Animated typing effect with rotating text
- Professional photo
- Call-to-action buttons
- Particle background effect

### 2. About Section

- Professional summary
- Education details
- Training information
- Statistics (CGPA, class rank, etc.)

### 3. Skills Section

- Categorized skill badges
- Frontend, Backend, and Other skills
- Hover effects and animations

### 4. Projects Section

- 3 project cards with screenshots
- Project descriptions and technologies
- Status badges (Private/Available on request)

### 5. CV Section

- Download CV button
- Links to Google Drive CV

### 6. Contact Section

- Contact information
- Social media links
- Professional details

## 🎨 Customization

### Personal Information

Edit the following in `index.html`:

```html
<!-- Update your name -->
<h1 class="display-4 fw-bold mb-3">
  Hello, I'm <span class="text-primary">Your Name</span>
</h1>

<!-- Update contact information -->
<div class="contact-item mb-4">
  <i class="bi bi-envelope-fill text-primary me-3"></i>
  <span>your-email@example.com</span>
</div>
```

### Profile Picture

Replace the image URL in the hero section:

```html
<img
  src="your-image-url"
  alt="Your Name"
  class="img-fluid rounded-circle shadow-lg"
/>
```

### CV Download

Update the CV download link:

```html
<a href="your-cv-url" class="btn btn-primary btn-lg" target="_blank">
  <i class="bi bi-download me-2"></i>Download CV
</a>
```

### Projects

Add or modify projects in the projects section:

```html
<div class="col-lg-4 mb-4">
  <div class="card project-card h-100">
    <img
      src="assets/projects/your-project.jpg"
      class="card-img-top"
      alt="Project Name"
    />
    <div class="card-body">
      <h5 class="card-title fw-bold">Project Name</h5>
      <p class="card-text">Project description...</p>
      <!-- Add more content -->
    </div>
  </div>
</div>
```

### Skills

Update skills in the skills section:

```html
<div class="skill-badges">
  <span class="badge bg-primary me-2 mb-2">Your Skill</span>
  <!-- Add more skills -->
</div>
```

## 🎯 Features Explained

### Theme Toggle

- Click the moon/sun icon in the navigation
- Theme preference is saved in localStorage
- Smooth transitions between themes

### Typing Animation

- Rotates through different titles
- Customizable in `script.js`
- Smooth typing and deleting effects

### Responsive Design

- Mobile-first approach
- Bootstrap 5 grid system
- Custom breakpoints for optimal viewing

### Animations

- Fade-in animations on scroll
- Hover effects on cards and buttons
- Smooth transitions throughout

## 📱 Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers

## 🔧 Development

### Local Development

1. Open `index.html` in your browser
2. Make changes to HTML, CSS, or JS files
3. Refresh browser to see changes
4. No build process required!

### File Structure

- `index.html`: Main HTML structure
- `style.css`: All custom CSS styles
- `script.js`: JavaScript functionality
- `assets/`: Images and documents

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 📞 Contact

- **Email**: abdullahtammamx@gmail.com
- **Phone**: +20 111 221 1474
- **Location**: Maadi, Cairo, Egypt
- **GitHub**: [github.com/Tammamxx](https://github.com/Tammamxx)
- **LinkedIn**: [linkedin.com/in/abdullah-tammam/](https://linkedin.com/in/abdullah-tammam/)

## 🙏 Acknowledgments

- [Bootstrap 5](https://getbootstrap.com/) for the responsive framework
- [Bootstrap Icons](https://icons.getbootstrap.com/) for the icon library
- [Google Fonts](https://fonts.google.com/) for typography

---

**Made with ❤️ by Abdullah Tammam**

_This portfolio showcases my skills as a Computer Science student and Web Developer, built with modern web technologies and best practices._
