# Quick Start Guide

## Prerequisites Check

Before deploying, ensure you have:
- ✅ Node.js installed (v18 or higher)
- ✅ Git installed (if not, see DEPLOYMENT.md)
- ✅ A GitHub account (for deployment)

## Local Development

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start development server:**
   ```bash
   npm run dev
   ```

3. **Build for production:**
   ```bash
   npm run build
   ```

## Git Setup (First Time)

1. **Initialize Git:**
   ```bash
   git init
   ```

2. **Add all files:**
   ```bash
   git add .
   ```

3. **Create first commit:**
   ```bash
   git commit -m "Initial commit"
   ```

4. **Connect to GitHub:**
   ```bash
   git remote add origin <your-repo-url>
   git branch -M main
   git push -u origin main
   ```

## Common Issues & Solutions

### Issue: "Git is not recognized"
**Solution:** Install Git from https://git-scm.com/download/win and restart your terminal.

### Issue: "npm command not found"
**Solution:** Install Node.js from https://nodejs.org/

### Issue: Build fails
**Solution:** 
- Delete `node_modules` folder
- Delete `package-lock.json`
- Run `npm install` again

### Issue: Tailwind styles not working
**Solution:** 
- Ensure `index.css` has Tailwind directives
- Check `tailwind.config.js` content paths
- Restart the dev server

## Project Structure

```
Portfolio/
├── .github/
│   └── workflows/        # GitHub Actions for deployment
├── components/           # React components
├── data/                 # Data files
├── .gitignore           # Git ignore rules
├── .gitattributes       # Git attributes
├── index.html           # HTML entry point
├── index.js             # JS entry point
├── index.css            # Global styles
├── App.jsx              # Main app component
├── package.json         # Dependencies
├── vite.config.js      # Vite configuration
├── tailwind.config.js  # Tailwind configuration
├── postcss.config.js   # PostCSS configuration
├── README.md           # Project documentation
└── DEPLOYMENT.md       # Deployment instructions
```

## Next Steps

1. Install Git (if not already installed)
2. Initialize Git repository
3. Create a GitHub repository
4. Push your code
5. Enable GitHub Pages in repository settings
6. Your site will auto-deploy on every push to main branch!

