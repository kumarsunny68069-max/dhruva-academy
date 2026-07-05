# Dhruva Academy — Public Website (Phase 1)

A responsive, high-fidelity public website for **Dhruva Academy** in Ghumarwin, HP. Built with clean, vanilla HTML5, CSS3, and JavaScript.

## Features
- **Dual Language**: Seamless dynamic translation between English (EN) and Hindi (हि).
- **Modern Animations**: 
  - Mouse-tracking 3D card tilt for desktop users.
  - IntersectionObserver reveals (fade-in, slide-up, stats incrementing).
  - CSS Scroll-driven header padding transition.
  - Drawing results sparkline on scroll.
- **Serverless Form**: Captures student enquiry details and redirects directly to WhatsApp.
- **Interactive Map**: Location-based Google Maps embed without requiring an API key.

---

## Local Development & Preview

The site is entirely self-contained in `index.html`. You can run it locally in any of the following ways:

### 1. Open the file directly
Simply double-click the `index.html` file or open it in your browser:
```bash
open index.html
```

### 2. Start a Python HTTP Server
Run this from your terminal in the project directory:
```bash
python3 -m http.server 8080
```
Then visit: [http://localhost:8080](http://localhost:8080)

---

## Deploying to GitHub

To push this repository to GitHub and deploy it:

1. **Verify Git Initialization** (already initialized locally):
   ```bash
   git status
   ```
2. **Commit the files**:
   ```bash
   git add .
   git commit -m "Initial commit of Dhruva Academy website"
   ```
3. **Create a new repository** on GitHub (do not initialize with README or license).
4. **Link the remote and push**:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/dhruva-academy.git
   git branch -M main
   git push -u origin main
   ```

Once pushed, you can deploy it instantly for free via **GitHub Pages**, **Vercel**, or **Netlify**!
