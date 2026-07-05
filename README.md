# Authentication System UI

A modern authentication interface with multiple screens (login, register, forgot password, OTP, reset password, email verification).

## Features

- 🎨 Beautiful vault-dial step tracker (desktop) and progress bar (mobile)
- 🔐 Password strength meter
- 📱 Responsive design
- 🎭 6 authentication screens
- ⚡ Built with React + Vite

## Local Development

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

The app will open at `http://localhost:3000/`

## Build for Production

```bash
npm run build
npm run preview
```

## Deployment

This project is configured for automatic deployment to GitHub Pages.

### Setup Instructions:

1. **Clone this repository** (if you haven't already):
   ```bash
   git clone https://github.com/Aadil-studio/Authentication-system-UI.git
   cd Authentication-system-UI
   ```

2. **If starting fresh, initialize git** (skip if already cloned):
   ```bash
   git init
   git remote add origin https://github.com/Aadil-studio/Authentication-system-UI.git
   ```

3. **Push to GitHub**:
   ```bash
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git push -u origin main
   ```

4. **Enable GitHub Pages**:
   - Go to your repo settings
   - Scroll to "Pages" section
   - Select "Deploy from a branch"
   - Choose: `gh-pages` branch, `root` folder
   - Click Save

5. **Site will be live at**: `https://aadil-studio.github.io/Authentication-system-UI/`

The GitHub Actions workflow will automatically build and deploy whenever you push to the `main` branch.

## Tech Stack

- React 18
- Vite
- Lucide React (icons)
- CSS-in-JS (inline styles)

## License

MIT
