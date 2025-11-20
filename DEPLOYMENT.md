# Deployment Guide

## Initial Git Setup

Since Git is not currently installed on your system, follow these steps:

### 1. Install Git
- Download Git from: https://git-scm.com/download/win
- Install it and restart your terminal

### 2. Initialize Git Repository

After installing Git, run these commands in your project directory:

```bash
# Initialize Git repository
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: Portfolio website"

# Add your remote repository (replace with your actual repo URL)
git remote add origin <your-github-repo-url>

# Push to GitHub
git branch -M main
git push -u origin main
```

## GitHub Pages Deployment

### Option 1: Using GitHub Actions (Recommended)

1. Create `.github/workflows/deploy.yml`:
```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install
      - run: npm run build
      - uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

2. Enable GitHub Pages in your repository settings:
   - Go to Settings > Pages
   - Source: GitHub Actions

### Option 2: Manual Deployment

1. Build the project:
```bash
npm run build
```

2. Push the `dist` folder to the `gh-pages` branch:
```bash
npm install -g gh-pages
gh-pages -d dist
```

## Vercel Deployment

1. Install Vercel CLI:
```bash
npm install -g vercel
```

2. Deploy:
```bash
vercel
```

## Netlify Deployment

1. Install Netlify CLI:
```bash
npm install -g netlify-cli
```

2. Deploy:
```bash
netlify deploy --prod
```

## Environment Variables

If you need environment variables, create a `.env` file (already in .gitignore):
```
VITE_API_URL=your_api_url
```

## Build Configuration

The project is configured to build to the `dist` folder. Make sure your hosting platform serves from this directory.

