# Krysy Ashesh Kobawala — Portfolio Website

A personal portfolio website built with HTML, CSS, and JavaScript. Designed for hosting on **GitHub Pages**.

## 🌐 Live Demo
After deploying: `https://<your-github-username>.github.io/krysy-portfolio/`

## 📁 Project Structure
```
krysy-portfolio/
├── index.html       # Main page
├── css/style.css    # All styles
├── js/main.js       # Interactivity
├── assets/          # Place resume.pdf here
└── README.md
```

## 🛠 Run Locally
```bash
python3 -m http.server 8080
# Open http://localhost:8080
```

## 🚀 Deploy to GitHub Pages

```bash
git init
git add .
git commit -m "Initial commit: portfolio website"
git branch -M main
git remote add origin https://github.com/<your-username>/krysy-portfolio.git
git push -u origin main
```

Then: **Repo → Settings → Pages → Source: main / (root) → Save**

## 📄 Add Your Resume
```bash
cp /path/to/resume.pdf assets/resume.pdf
```

## ✏️ Customization
| What | Where |
|---|---|
| Colors & fonts | `css/style.css` → `:root` |
| Content & text | `index.html` |
| New project | Copy `.project-card` block |
