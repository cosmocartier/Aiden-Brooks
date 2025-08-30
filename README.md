# Aiden Brooks - Portfolio Website

A modern, responsive portfolio website for Aiden Brooks, a multidisciplinary Design & Art Director. Built with React, Vite, and modern web technologies to showcase creative work with smooth animations and professional presentation.

## 🚀 Features

- **Modern React Architecture**: Built with React 18 and Vite for optimal performance
- **Smooth Animations**: Framer Motion for page transitions and GSAP for scroll animations
- **Responsive Design**: Mobile-first approach with custom CSS
- **Smooth Scrolling**: Enhanced scrolling experience with Lenis
- **Dark Theme**: Minimalist black and white design aesthetic
- **Custom Typography**: Notch Grotesk font family
- **Infinite Scroll**: Projects gallery with infinite scrolling
- **Interactive Navigation**: Expandable navbar with external links
- **SEO Optimized**: Dynamic page titles and meta tags

## 📁 Project Structure

```
src/
├── assets/           # Images, fonts, and static assets
│   ├── archive/      # Archive project images
│   ├── fonts/        # Custom font files
│   ├── nav/          # Navigation article images
│   ├── projects/     # Project showcase images
│   ├── sample-projects/ # Sample project images
│   └── sfx/          # Sound effects
├── components/       # Reusable React components
│   ├── footer/       # Footer component
│   ├── navbar/       # Navigation component
│   ├── preview/      # Project preview components
│   └── transition/   # Page transition components
├── pages/           # Main application pages
│   ├── archive/     # Archive page
│   ├── home/        # Home/hero page
│   ├── information/ # About/information page
│   ├── projects/    # Projects showcase page
│   └── sampleproject/ # Sample project detail page
├── App.jsx          # Main application component
├── App.css          # Application styles
├── index.css        # Global styles and CSS variables
└── main.jsx         # Application entry point
```

## 🛠️ Technology Stack

- **Frontend Framework**: React 18.3.1
- **Build Tool**: Vite 5.4.1
- **Routing**: React Router DOM 6.26.1
- **Animations**: 
  - Framer Motion 11.3.30 (page transitions)
  - GSAP 3.12.5 (scroll animations)
- **Smooth Scrolling**: Lenis 1.1.13
- **Styling**: Custom CSS with CSS Variables
- **Font**: Notch Grotesk (custom font family)
- **Development Tools**: ESLint, TypeScript types

## 📋 Prerequisites

Before running this application, make sure you have the following installed:

- **Node.js** (version 16 or higher)
- **npm** or **yarn** package manager

### Check your Node.js version:
```bash
node --version
npm --version
```

## 🚀 Installation & Setup

### 1. Clone the Repository
```bash
git clone <repository-url>
cd aiden-brooks
```

### 2. Install Dependencies
```bash
npm install
# or
yarn install
```

### 3. Start Development Server
```bash
npm run dev
# or
yarn dev
```

The application will be available at `http://localhost:5173`

### 4. Build for Production
```bash
npm run build
# or
yarn build
```

### 5. Preview Production Build
```bash
npm run preview
# or
yarn preview
```

## 📱 Available Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build application for production
- `npm run preview` - Preview production build locally
- `npm run lint` - Run ESLint to check code quality

## 🌐 Pages & Navigation

### Main Pages:
1. **Home** (`/`) - Hero section with animated text effects
2. **Projects** (`/projects`) - Portfolio showcase with infinite scroll
3. **Archive** (`/archive`) - Additional project archive
4. **Information** (`/information`) - About page with services and experience
5. **Sample Project** (`/sample-project`) - Detailed project view

### Navigation Features:
- Responsive navbar with smooth transitions
- External article links that expand on hover
- Dynamic page titles for SEO
- Smooth page transitions with Framer Motion

## 🎨 Design System

### Color Palette:
- **Background**: `#000` (Black)
- **Text**: `#fff` (White)
- **Accents**: `rgba(255, 255, 255, 0.125)` (Semi-transparent white)

### Typography:
- **Primary Font**: Notch Grotesk
- **Weights**: 300 (Light), 500 (Regular), 700 (Bold)
- **Base Font Size**: 12px
- **Headings**: 3.75em (60px)

### Animations:
- Page transitions using Framer Motion
- Scroll-triggered animations with GSAP
- Text enhancement effects on hero page
- Smooth scrolling with Lenis

## 🚀 Deployment

### Option 1: Vercel (Recommended)

1. **Install Vercel CLI**:
```bash
npm install -g vercel
```

2. **Deploy**:
```bash
vercel
```

3. **Follow the prompts** to connect your repository and deploy

### Option 2: Netlify

1. **Install Netlify CLI**:
```bash
npm install -g netlify-cli
```

2. **Build and deploy**:
```bash
npm run build
netlify deploy --prod --dir=dist
```

### Option 3: Traditional Web Server

1. **Build the application**:
```bash
npm run build
```

2. **Upload the `dist` folder** to your web server

3. **Configure your server** to serve the static files:
   - Set the document root to the `dist` folder
   - Configure URL rewriting for React Router (see below)

### Server Configuration for React Router

Since this application uses React Router with client-side routing, you need to configure your server to handle route fallbacks:

#### Apache (.htaccess):
```apache
RewriteEngine On
RewriteBase /
RewriteRule ^index\.html$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.html [L]
```

#### Nginx:
```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

#### Express.js:
```javascript
app.get('*', (req, res) => {
  res.sendFile(path.join(__dirname, 'dist', 'index.html'));
});
```

## 🔧 Environment Variables

This application doesn't require any environment variables for basic functionality. However, if you need to add API endpoints or external services, you can create a `.env` file:

```env
VITE_API_URL=your_api_url_here
VITE_ANALYTICS_ID=your_analytics_id
```

## 📦 Dependencies

### Production Dependencies:
- `react` (^18.3.1) - React library
- `react-dom` (^18.3.1) - React DOM rendering
- `react-router-dom` (^6.26.1) - Client-side routing
- `framer-motion` (^11.3.30) - Animation library
- `gsap` (^3.12.5) - Professional animation library
- `lenis` (^1.1.13) - Smooth scrolling

### Development Dependencies:
- `@vitejs/plugin-react` (^4.3.1) - Vite React plugin
- `vite` (^5.4.1) - Build tool
- `eslint` (^9.9.0) - Code linting
- `@types/react` (^18.3.3) - TypeScript types for React
- `@types/react-dom` (^18.3.0) - TypeScript types for React DOM

## 🐛 Troubleshooting

### Common Issues:

1. **Port already in use**:
   ```bash
   # Kill process on port 5173
   lsof -ti:5173 | xargs kill -9
   ```

2. **Node modules issues**:
   ```bash
   rm -rf node_modules package-lock.json
   npm install
   ```

3. **Build errors**:
   ```bash
   npm run lint
   # Fix any linting issues before building
   ```

4. **Font loading issues**:
   - Ensure font files are in the correct location (`src/assets/fonts/`)
   - Check font file names match the CSS @font-face declarations

## 📄 License

This project is part of the CG MWT AUG 2024 template collection. Please refer to the project guidelines for usage terms.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📞 Support

For support and questions:
- Check the troubleshooting section above
- Review the code comments for implementation details
- Open an issue in the repository

---

**Built with ❤️ using React, Vite, and modern web technologies**
