# 🌟 Personal Portfolio Website

A modern, responsive portfolio website showcasing my AI/ML projects and skills. Built with HTML, CSS, and vanilla JavaScript.

![Portfolio](https://img.shields.io/badge/Portfolio-Live-brightgreen)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## 🎯 About

This is my personal portfolio website where I showcase my work as a B.Tech AIML Graduate. The website features a clean, modern design with a focus on AI/ML projects, technical skills, and professional experience.

## ✨ Features

- **Multi-Page Architecture**: Separate pages for Home, Projects, Skills, and Contact
- **Responsive Design**: Fully responsive layout that works on all devices
- **Typewriter Effect**: Dynamic text animation on the homepage
- **Project Showcase**: 6 featured AI/ML projects with live GitHub links
- **Skills Display**: Comprehensive overview of technical expertise
- **Interactive Navigation**: Smooth navigation between pages
- **Professional Styling**: Modern gradient backgrounds and hover effects
- **Contact Integration**: Direct links to email, LinkedIn, and GitHub

## 📁 Project Structure

```
mysite/
│
├── index.html           # Homepage with hero section
├── skills.html          # Skills and expertise page
├── projects.html        # Projects showcase page
├── contact.html         # Contact information page
├── style.css            # Main stylesheet
├── image.ico            # Profile picture and favicon
└── README.md            # Project documentation
```

## 🚀 Featured Projects

1. **Netflix Content Recommender** - ML-powered recommendation system
2. **AI Resume Parser & Skill Matcher** - NLP-based resume analysis
3. **AI Chatbot** - Llama 3.3 powered conversational AI
4. **AI Object Detection** - Computer vision implementation
5. **Parse Tree Visualization** - Compiler design visualization tool
6. **Crime Data Visualization Platform** - Interactive data analysis

## 🛠️ Technologies Used

### Frontend
- HTML5
- CSS3 (Custom Properties, Flexbox, Grid)
- Vanilla JavaScript

### Design Features
- Custom CSS animations
- Gradient backgrounds
- Responsive grid layouts
- Smooth transitions
- Typewriter effect
- Card-based design system

### Fonts
- Inter (Google Fonts)

## 💻 Installation & Setup

### Option 1: Direct Browser Opening
1. Clone the repository:
   ```bash
   git clone https://github.com/prakruthis0803/My-Portfolio.git
   cd My-Portfolio
   ```

2. Open `index.html` in your browser:
   - Right-click on `index.html`
   - Select "Open with" → Your preferred browser

### Option 2: Using Python HTTP Server
1. Navigate to the project directory:
   ```bash
   cd My-Portfolio
   ```

2. Start a local server:
   ```bash
   # Python 3
   python -m http.server 8000
   ```

3. Open your browser and visit:
   ```
   http://localhost:8000
   ```

### Option 3: Using Live Server (VS Code)
1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

## 📚 Pages Overview

### 🏠 Home (`index.html`)
- Hero section with typewriter effect
- Profile image with animated entrance
- Call-to-action button linking to projects

### 💼 Projects (`projects.html`)
- Grid layout of 6 featured projects
- Project cards with descriptions
- Technology stack tags
- Direct links to GitHub repositories

### 🎯 Skills (`skills.html`)
- 6 skill categories:
  - Machine Learning
  - NLP & LLMs
  - Computer Vision
  - Data Science
  - Web Development
  - Tools & Libraries
- Interactive hover effects
- Tag-based skill organization

### 📧 Contact (`contact.html`)
- Email contact card
- LinkedIn profile link
- GitHub profile link
- Interactive hover animations

## 🎨 Color Scheme

```css
--bg-color: #0f172a       /* Dark blue background */
--text-color: #f8fafc     /* Light text */
--accent-color: #38bdf8   /* Cyan accent */
```

## 🌐 Deployment

### GitHub Pages
1. Go to repository Settings
2. Navigate to Pages section
3. Select branch: `main`
4. Select folder: `/ (root)`
5. Click Save
6. Your site will be live at: `https://prakruthis0803.github.io/My-Portfolio/`

### Netlify
1. Connect your GitHub repository to Netlify
2. Build command: (leave empty for static site)
3. Publish directory: `/`
4. Deploy!

### Vercel
1. Import your GitHub repository
2. Framework Preset: Other
3. Deploy

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px to 1199px
- **Mobile**: Below 768px

## 🔧 Customization

### Update Profile Information
Edit the following in `index.html`:
```html
<h1>Hi, I'm <span class="highlight typewriter" id="typewriter"></span></h1>
<p>B.Tech AIML Graduate | Building Intelligent Solutions with Data</p>
```

### Change Typewriter Text
Modify the JavaScript in `index.html`:
```javascript
const text = "Prakruthi";  // Change this to your name
```

### Update Contact Details
Edit links in `contact.html`:
- Email: `mailto:your.email@example.com`
- LinkedIn: `https://linkedin.com/in/yourprofile`
- GitHub: `https://github.com/yourusername`

### Add New Projects
In `projects.html`, copy the project card structure:
```html
<div class="project-card">
    <div class="project-header">
        <h3>Project Name</h3>
        <span class="project-type">Category</span>
    </div>
    <p>Description</p>
    <div class="tech-stack">
        <span>Tech 1</span>
        <span>Tech 2</span>
    </div>
    <a href="github-link" class="project-link" target="_blank">View Project →</a>
</div>
```

## 🚀 Future Enhancements

- [ ] Add dark/light mode toggle
- [ ] Implement smooth scroll animations
- [ ] Add blog section
- [ ] Include project filtering
- [ ] Add testimonials section
- [ ] Integrate contact form with backend
- [ ] Add analytics tracking
- [ ] Implement lazy loading for images

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Prakruthi S**

- GitHub: [@prakruthis0803](https://github.com/prakruthis0803)
- LinkedIn: [prakruthis0803](https://linkedin.com/in/prakruthis0803)
- Email: prakruthis0803@gmail.com

## 🙏 Acknowledgments

- Font: [Inter](https://fonts.google.com/specimen/Inter) by Google Fonts
- Icons: Emoji icons for visual appeal
- Inspiration: Modern portfolio design trends

---

⭐ If you find this portfolio helpful, please consider giving it a star!

**Built with ❤️ and passion for AI/ML**
