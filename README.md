# MoleculensXR Vision

<div align="center">

![MoleculensXR Vision](public/logo.png)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

**A cutting-edge web application for molecular visualization in Augmented Reality**

[Demo](https://your-demo-url.com) • [Documentation](https://your-docs-url.com) • [Report Bug](https://github.com/your-username/moleculens-xr-vision/issues) • [Request Feature](https://github.com/your-username/moleculens-xr-vision/issues)

</div>

---

## 🚀 Overview

MoleculensXR Vision revolutionizes molecular education and research by bringing complex molecular structures to life through browser-based Augmented Reality. No specialized equipment or app downloads required – just open your browser and explore the molecular world in 3D space.

### 🎯 Key Benefits

- **Zero Installation**: Full AR experience directly in web browsers
- **Universal Access**: Works on desktop, tablet, and mobile devices
- **Educational Excellence**: Designed for students, educators, and researchers
- **Real-time Interaction**: Intuitive 3D manipulation and exploration
- **Performance Optimized**: Built with modern web technologies for smooth experience

---

## ✨ Features

### Core Functionality

- 🥽 **Browser-Based AR**: WebXR-powered molecular visualization
- 🔄 **Interactive 3D Models**: Rotate, zoom, and manipulate molecular structures
- 📱 **Cross-Platform**: Responsive design for all devices
- 🎨 **Modern UI**: Clean, intuitive interface with shadcn/ui components
- 🌙 **Dark/Light Mode**: Adaptive theming for user preference

### Advanced Features

- 📊 **Data Visualization**: Molecular property charts and analytics
- 🔍 **Search & Filter**: Find specific molecules quickly
- 💾 **Save & Share**: Bookmark favorite structures and share sessions
- 📚 **Educational Content**: Integrated learning materials and guides
- 🎯 **Accessibility**: WCAG compliant for inclusive access

---

## 🛠️ Technology Stack

### Frontend Architecture

```
React 18 + TypeScript + Vite
├── UI Framework: shadcn/ui + Radix UI
├── Styling: Tailwind CSS + CSS Modules
├── State Management: TanStack Query + React Hook Form
├── Routing: React Router v6
├── Charts: Recharts
└── Animations: Tailwind CSS Animate + Framer Motion
```

### Development Tools

- **Build Tool**: Vite with SWC
- **Type Checking**: TypeScript 5.5+
- **Linting**: ESLint 9 with React hooks plugin
- **Styling**: PostCSS + Autoprefixer
- **Package Manager**: npm/bun support

---

## 🚀 Quick Start

### Prerequisites

Ensure you have the following installed:

- **Node.js**: v18.0.0 or higher ([Download](https://nodejs.org/))
- **Package Manager**: npm (included with Node.js) or [bun](https://bun.sh/)

### Installation & Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-username/moleculens-xr-vision.git
   cd moleculens-xr-vision
   ```

2. **Install dependencies**

   ```bash
   # Using npm
   npm install

   # Using bun (recommended for faster installs)
   bun install
   ```

3. **Start development server**

   ```bash
   # Using npm
   npm run dev

   # Using bun
   bun dev
   ```

4. **Open in browser**
   Navigate to `http://localhost:5173` to see the application running.

### Environment Setup

Create a `.env.local` file in the root directory:

```env
VITE_APP_TITLE=MoleculensXR Vision
VITE_API_BASE_URL=https://api.your-domain.com
VITE_ENABLE_AR=true
```

---

## 📋 Available Scripts

| Command             | Description                               |
| ------------------- | ----------------------------------------- |
| `npm run dev`       | Start development server with hot reload  |
| `npm run build`     | Build production-ready application        |
| `npm run build:dev` | Build with development mode optimizations |
| `npm run preview`   | Preview production build locally          |
| `npm run lint`      | Run ESLint for code quality checks        |

---

## 🏗️ Project Structure

```
moleculens-xr-vision/
├── public/                 # Static assets
├── src/
│   ├── components/        # Reusable UI components
│   │   ├── ui/           # shadcn/ui components
│   │   └── features/     # Feature-specific components
│   ├── hooks/            # Custom React hooks
│   ├── lib/              # Utility functions and configurations
│   ├── pages/            # Route components
│   ├── styles/           # Global styles and Tailwind config
│   └── types/            # TypeScript type definitions
├── dist/                 # Production build output
└── docs/                 # Documentation files
```

---

## 🔄 Development Workflow

### 1. Feature Development

```bash
# Create feature branch
git checkout -b feature/your-feature-name

# Make changes and commit
git add .
git commit -m "feat: add your feature description"

# Push and create PR
git push origin feature/your-feature-name
```

### 2. Code Quality Checks

```bash
# Run linting
npm run lint

# Type checking
npx tsc --noEmit

# Build verification
npm run build
```

### 3. Testing Strategy

- **Unit Tests**: Component and utility function testing
- **Integration Tests**: Feature workflow testing
- **E2E Tests**: Full user journey validation
- **Visual Tests**: UI consistency across devices

---

## 🚀 Deployment

### Production Build

```bash
# Create optimized production build
npm run build

# Preview production build locally
npm run preview
```

### Deployment Options

#### Vercel (Recommended)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
```

#### Netlify

```bash
# Build command: npm run build
# Publish directory: dist
```

#### Docker

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "run", "preview"]
```

---

## 🤝 Contributing

We welcome contributions from the community! Please read our [Contributing Guidelines](CONTRIBUTING.md) before submitting PRs.

### Development Setup

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Standards

- Follow TypeScript best practices
- Use conventional commit messages
- Maintain test coverage above 80%
- Ensure accessibility compliance (WCAG 2.1 AA)

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🆘 Support & Community

- 📖 **Documentation**: [Full documentation](https://your-docs-url.com)
- 🐛 **Bug Reports**: [GitHub Issues](https://github.com/your-username/moleculens-xr-vision/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/your-username/moleculens-xr-vision/discussions)
- 📧 **Email**: support@your-domain.com

---

<div align="center">

**Made with ❤️ by the MoleculensXR Team**

[⭐ Star this repo](https://github.com/your-username/moleculens-xr-vision) • [🐦 Follow us](https://twitter.com/your-handle) • [🌐 Visit our website](https://your-website.com)

</div>
