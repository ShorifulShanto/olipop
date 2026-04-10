# Olipop — Fresh Cold-Pressed Juice

This is a modern NextJS e-commerce prototype for Olipop, featuring real-time Firestore integration, GenAI flavor descriptions, and a sophisticated sage green (#A1BC98) theme.

## 🚀 GitHub Integration & Deployment

This project is configured for automatic deployment via **Firebase App Hosting**.

### 1. Push to GitHub

To push this project to your own GitHub repository:

1. **Initialize Git** in this project directory:
   ```bash
   git init
   ```
2. **Add your files**:
   ```bash
   git add .
   ```
3. **Commit your changes**:
   ```bash
   git commit -m "Initial commit of Olipop prototype"
   ```
4. **Link your GitHub repository**:
   ```bash
   git remote add origin https://github.com/ShorifulShanto/olipop.git
   ```
5. **Push to GitHub**:
   ```bash
   git branch -M main
   git push -u origin main
   ```

### 2. Publish to the Web

To publish your app and enable automatic deploys:

1. Go to the [Firebase Console](https://console.firebase.google.com/).
2. Select your project.
3. In the left sidebar, navigate to **Build > App Hosting**.
4. Click **Get Started** and follow the prompts to connect your GitHub repository (`ShorifulShanto/olipop`).
5. Choose the `main` branch for automatic deployments.
6. Firebase will automatically build and deploy your Next.js app on every push to `main`.

## ✨ Features

- **Real-time Catalog**: Managed via Firestore with instant home-page updates.
- **Admin Dashboard**: Restricted access for catalog management and activity logging.
- **Dynamic Theming**: Interactive Hero section that adapts to the current flavor.
- **Sage Green Theme**: Professional aesthetic using `#A1BC98`.
- **Modern UI**: Built with Radix UI, Tailwind CSS, and Framer-inspired animations.
