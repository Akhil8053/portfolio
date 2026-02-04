# 🚀 Portfolio - G. Nishi Akhil Dev

A modern, premium portfolio website showcasing my work as a Developer and Ethical Hacker.

![Portfolio Preview](https://img.shields.io/badge/Status-Live-success?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## ✨ Features

- **Modern Design**: Dark theme with animated gradient effects and glassmorphism
- **Responsive Layout**: Optimized for all devices (desktop, tablet, mobile)
- **Interactive Animations**: Smooth scroll effects, hover animations, and dynamic elements
- **Contact Form**: Functional contact form with validation
- **Performance Optimized**: Fast loading with minimal dependencies

## 🛠️ Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Custom properties, Grid, Flexbox, animations
- **JavaScript (Vanilla)** - Interactive features and scroll effects
- **Google Fonts** - Inter & JetBrains Mono

## 📂 Project Structure

```
portfolio/
├── index.html          # Main HTML file
├── style.css           # Stylesheet with design system
├── script.js           # JavaScript for interactions
├── vercel.json         # Vercel deployment config
├── package.json        # Project metadata
├── .gitignore          # Git ignore rules
└── README.md           # This file
```

## 🚀 Deployment on Vercel

### Option 1: Deploy via Vercel CLI

1. **Install Vercel CLI** (if not already installed):
   ```bash
   npm install -g vercel
   ```

2. **Login to Vercel**:
   ```bash
   vercel login
   ```

3. **Deploy**:
   ```bash
   vercel
   ```

4. **Deploy to Production**:
   ```bash
   vercel --prod
   ```

### Option 2: Deploy via Vercel Dashboard

1. **Push to GitHub**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/Akhil8053/portfolio.git
   git push -u origin main
   ```

2. **Import on Vercel**:
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository
   - Click "Deploy"

### Option 3: One-Click Deploy

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/Akhil8053/portfolio)

## 🔧 Local Development

Simply open `index.html` in your browser, or use a local server:

**Using Python:**
```bash
python -m http.server 8000
```

**Using Node.js (http-server):**
```bash
npx http-server
```

**Using VS Code:**
- Install "Live Server" extension
- Right-click `index.html` and select "Open with Live Server"

## 📝 Customization

### Update Personal Information
Edit the following sections in `index.html`:
- Hero section (lines 47-76)
- About section (lines 115-165)
- Skills section (lines 175-250)
- Projects section (lines 260-340)
- Contact section (lines 350-400)

### Modify Colors
Update CSS variables in `style.css` (lines 2-45):
```css
:root {
    --accent-primary: #6366f1;
    --accent-secondary: #8b5cf6;
    /* ... more variables */
}
```

### Add Projects
Duplicate the `.project-card` structure in `index.html` and update:
- Project title
- Description
- Technologies
- Project link
- Image

## 📧 Contact

- **Email**: gn.akhildev@gmail.com
- **GitHub**: [@Akhil8053](https://github.com/Akhil8053)

## 📄 License

MIT License - feel free to use this template for your own portfolio!

---

**Built with 💜 by G. Nishi Akhil Dev**
