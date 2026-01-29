# Portfolio Website with Flask

A professional portfolio website built with Flask to showcase your work, projects, and skills. Beautiful responsive design with modern styling.

## Features

- **Responsive Design**: Mobile-first approach for all devices
- **Project Showcase**: Display your best work with descriptions
- **Skill Sections**: Highlight your technical expertise
- **Contact Section**: Easy way for visitors to reach you
- **Professional Layout**: Modern, clean design
- **Static Assets**: CSS, JavaScript, and images included
- **Template Rendering**: Dynamic content with Jinja2

## How to Use

1. **Install Flask**: `pip install flask`

2. **Run server**: `python server.py`

3. **Open browser**: Navigate to `http://localhost:5000`

4. **Customize content**: Edit templates and update information

## File Structure

```
day56_MyWebsite/
├── server.py            # Flask application
├── static/
│   ├── css/
│   │   └── styles.css
│   └── images/
│       └── [your images]
└── templates/
    └── index.html       # Main template
```

## Requirements

- Python 3.x
- Flask

## Installation

```bash
pip install flask
```

## Flask Application

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def home():
    return render_template("index.html")

if __name__ == '__main__':
    app.run(debug=True)
```

## Customization Guide

### 1. Update Personal Information

Edit `templates/index.html`:

- Your name
- Professional title
- Bio/About section
- Contact information

### 2. Customize Styling

Edit `static/css/styles.css`:

- Color scheme
- Fonts
- Layout
- Spacing
- Animations

### 3. Add Projects

Create sections for your projects:

```html
<div class="project">
    <h3>Project Title</h3>
    <p>Description</p>
    <img src="{{ url_for('static', filename='images/project.jpg') }}">
    <a href="#">View Project</a>
</div>
```

### 4. Add Images

Place images in `static/images/`:

- Profile picture
- Project screenshots
- Background images
- Icons

## HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your Name - Portfolio</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='css/styles.css') }}">
</head>
<body>
    <nav><!-- Navigation --></nav>
    <header><!-- Hero section --></header>
    <main>
        <section id="about"><!-- About --></section>
        <section id="projects"><!-- Projects --></section>
        <section id="skills"><!-- Skills --></section>
        <section id="contact"><!-- Contact --></section>
    </main>
    <footer><!-- Footer --></footer>
</body>
</html>
```

## Key Sections

### Navigation

```html
<nav class="navbar">
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#projects">Projects</a>
    <a href="#skills">Skills</a>
    <a href="#contact">Contact</a>
</nav>
```

### Hero Section

```html
<header class="hero">
    <h1>Your Name</h1>
    <p class="tagline">Your Professional Title</p>
    <a href="#projects" class="cta-button">View My Work</a>
</header>
```

### About Section

```html
<section id="about">
    <h2>About Me</h2>
    <p>Your bio and background information...</p>
</section>
```

### Projects Section

```html
<section id="projects">
    <h2>Projects</h2>
    <div class="projects-grid">
        <article class="project-card">
            <img src="{{ url_for('static', filename='images/project1.jpg') }}">
            <h3>Project Title</h3>
            <p>Description</p>
            <a href="#">View Project</a>
        </article>
    </div>
</section>
```

### Skills Section

```html
<section id="skills">
    <h2>Skills</h2>
    <div class="skills-list">
        <span class="skill">Python</span>
        <span class="skill">Flask</span>
        <span class="skill">JavaScript</span>
    </div>
</section>
```

### Contact Section

```html
<section id="contact">
    <h2>Get In Touch</h2>
    <form method="POST" action="/contact">
        <input type="email" placeholder="Your email">
        <textarea placeholder="Your message"></textarea>
        <button type="submit">Send</button>
    </form>
</section>
```

## CSS Styling Tips

### Responsive Grid

```css
.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
}

@media (max-width: 768px) {
    .projects-grid {
        grid-template-columns: 1fr;
    }
}
```

### Navigation Sticky

```css
nav {
    position: sticky;
    top: 0;
    background: white;
    z-index: 100;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}
```

### Smooth Scrolling

```css
html {
    scroll-behavior: smooth;
}
```

### Typography

```css
h1 { font-size: 3rem; }
h2 { font-size: 2rem; }
p { line-height: 1.6; }
```

## Adding Features

### Contact Form Handler

```python
from flask import request

@app.route('/contact', methods=['POST'])
def contact():
    email = request.form['email']
    message = request.form['message']
    # Save to database or send email
    return "Thank you for your message!"
```

### Dynamic Projects

```python
@app.route('/')
def home():
    projects = [
        {'title': 'Project 1', 'description': '...', 'image': '...'},
        {'title': 'Project 2', 'description': '...', 'image': '...'},
    ]
    return render_template("index.html", projects=projects)
```

### Dynamic Skills

```python
@app.route('/')
def home():
    skills = ['Python', 'Flask', 'JavaScript', 'HTML/CSS']
    return render_template("index.html", skills=skills)
```

## Performance Optimization

1. **Minify Assets**:
   - Compress CSS and JavaScript
   - Use minified versions

2. **Optimize Images**:
   - Use appropriate formats (JPG, PNG, WebP)
   - Compress file sizes
   - Use responsive images

3. **Caching**:
   - Set cache headers
   - Use CDN for static assets

4. **Code Splitting**:
   - Load JavaScript conditionally
   - Lazy load images

## SEO Best Practices

```html
<head>
    <meta name="description" content="Developer portfolio showcase">
    <meta name="keywords" content="developer, portfolio, projects">
    <meta name="author" content="Your Name">
    <link rel="canonical" href="https://yoursite.com">
    
    <!-- Open Graph -->
    <meta property="og:title" content="Your Portfolio">
    <meta property="og:description" content="Your professional portfolio">
    <meta property="og:image" content="thumbnail.jpg">
</head>
```

## Accessibility

```html
<!-- Semantic HTML -->
<nav aria-label="Main navigation"></nav>
<main></main>

<!-- ARIA labels -->
<button aria-label="Toggle navigation menu">☰</button>

<!-- Alt text -->
<img src="project.jpg" alt="Screenshot of project dashboard">

<!-- Keyboard navigation -->
<a href="#main-content">Skip to main content</a>
```

## Deployment Options

### Heroku

```bash
heroku create your-portfolio
git push heroku main
```

### PythonAnywhere

- Easy Python hosting
- Free tier available
- No credit card needed

### GitHub Pages + Flask API

- Static hosting with dynamic backend
- Cost-effective solution

### Traditional Hosting

- VPS with SSH access
- Use Gunicorn + Nginx
- More control and customization

## Local Development

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install flask

# Run server
python server.py

# Visit http://localhost:5000
```

## Production Deployment

```python
# Use environment variables
import os

DEBUG = os.getenv('DEBUG', False)
SECRET_KEY = os.getenv('SECRET_KEY')

if __name__ == '__main__':
    app.run(debug=DEBUG, host='0.0.0.0')
```

## Resources

- Flask Documentation: <https://flask.palletsprojects.com/>
- CSS Guide: <https://developer.mozilla.org/en-US/docs/Web/CSS>
- Responsive Design: <https://web.dev/responsive-web-design-basics/>
- Web Accessibility: <https://www.w3.org/WAI/>

## Tips for Success

1. **Keep it simple**: Don't overcomplicate
2. **Mobile first**: Test on all devices
3. **Fast loading**: Optimize assets
4. **Clear hierarchy**: Easy to navigate
5. **Professional tone**: Reflect your brand
6. **Updated content**: Keep portfolio fresh
7. **Call to action**: Make it easy to contact

Showcase your amazing work! ✨
