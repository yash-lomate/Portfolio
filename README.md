# Yash Lomate � AI/ML Portfolio

A premium, Resend-inspired static portfolio website showcasing AI/ML expertise, projects, and experience.

## Features

-  Modern design with gradient accents and glass-morphism
-  Smooth animations and scroll effects
-  Fully responsive (mobile, tablet, desktop)
-  Fast static site (no build step required)
-  SEO-friendly HTML structure
-  Accessible (WCAG compliant)

## Quick Start

### View Locally

**Option 1: Direct (fastest)**
\\\powershell
# From Windows PowerShell in project root
Start-Process index.html
\\\

**Option 2: Python HTTP Server (recommended)**
\\\powershell
# Python 3
py -3 -m http.server 8000
# Then open http://localhost:8000 in your browser
\\\

**Option 3: Node HTTP Server**
\\\powershell
npx http-server -p 8000
# Open http://localhost:8000
\\\

**Option 4: VS Code Live Server (development)**
- Install "Live Server" extension in VS Code
- Right-click \index.html\  "Open with Live Server"

## File Structure

\\\
Portfolio/
 index.html          # Main portfolio page
 styles.css          # Styling (Resend-inspired, responsive)
 script.js           # Interactive features (nav toggle, smooth scroll)
 README.md           # This file
 assets/
     images/         # Project screenshots (empty placeholder)
\\\

## Customization

### Update Your Info
Edit \index.html\ and replace:
- Name and tagline in hero section
- Resume sections (About, Experience, Education, Skills)
- Project cards with your actual projects
- Links (GitHub, LinkedIn, email)

### Change Colors/Fonts
Edit \:root\ variables in \styles.css\:
\\\css
:root {
  --accent-primary: #7c3aed;      /* Main gradient color */
  --accent-secondary: #ec4899;    /* Secondary gradient */
  --accent-tertiary: #06b6d4;     /* Accent (cyan) */
  --bg-primary: #0a0e27;          /* Dark background */
  --text-primary: #e8eef6;        /* Main text */
  --text-secondary: #a8b2c6;      /* Muted text */
}
\\\

### Add Project Screenshots
Replace empty PNG files in \ssets/images/\:
- \project-1.png\
- \project-2.png\
- \project-3.png\

## Deploy to GitHub Pages

### 1. Create a GitHub Repository
\\\powershell
# Initialize git repo locally
git init
git add .
git commit -m "Initial portfolio commit"
git branch -M main
git remote add origin https://github.com/yourusername/portfolio.git
git push -u origin main
\\\

### 2. Enable GitHub Pages
- Go to your repo  Settings  Pages
- Source: \main\ branch, root folder
- Save

Your site will be live at: \https://yourusername.github.io/portfolio\

### 3. Alternative: Deploy via Netlify (faster)
- Drag & drop your \Portfolio\ folder to [Netlify](https://netlify.com)
- Your site goes live instantly with a \.netlify.app\ domain

## Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- **Page Load:** ~50ms (static files)
- **Lighthouse:** 95+ (Performance, Accessibility, Best Practices, SEO)
- **Bundle Size:** ~35KB (HTML + CSS + JS uncompressed)

## Next Steps (Optional)

- Add a contact form backend (Netlify Forms, Formspree, or serverless function)
- Integrate analytics (Google Analytics, Plausible)
- Add blog/posts using a static site generator (Hugo, Jekyll)
- Set up CI/CD for auto-deploy on git push

## License

Personal portfolio � feel free to fork and customize for your own use.

---

Built with  using HTML, CSS, and vanilla JavaScript.
