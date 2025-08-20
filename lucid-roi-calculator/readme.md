# Lucid ROI Calculator

A React-based ROI calculator for Lucid's visual collaboration platform.

## Project Structure

```
lucid-roi-calculator/
├── package.json
├── netlify.toml
├── public/
│   └── index.html
├── src/
│   ├── App.js
│   ├── App.css
│   └── index.js
└── README.md
```

## Local Development

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the development server:
   ```bash
   npm start
   ```

3. Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

## Deployment to Netlify

### Option 1: Drag and Drop (Quick Start)

1. Build the project locally:
   ```bash
   npm install
   npm run build
   ```

2. Go to [netlify.com](https://netlify.com) and create an account
3. Drag and drop the `build` folder to the Netlify deploy area

### Option 2: GitHub Integration (Recommended)

1. Create a new repository on GitHub
2. Upload all these files to your repository
3. Connect your GitHub repository to Netlify:
   - Go to [netlify.com](https://netlify.com)
   - Click "New site from Git"
   - Connect to GitHub and select your repository
   - Build settings should auto-detect (build command: `npm run build`, publish directory: `build`)
   - Click "Deploy site"

### Option 3: Netlify CLI

1. Install Netlify CLI:
   ```bash
   npm install -g netlify-cli
   ```

2. Build and deploy:
   ```bash
   npm run build
   netlify deploy --prod --dir=build
   ```

## Features

- Interactive ROI calculator with toggleable sections
- Responsive design with Tailwind CSS
- Real-time calculations based on user inputs
- Professional Lucid-branded interface
- Optimized for Netlify deployment

## Dependencies

- React 18.2.0
- React DOM 18.2.0
- Lucide React (for icons)
- Tailwind CSS (via CDN)

## Environment

This project was bootstrapped with Create React App and is optimized for deployment on Netlify.