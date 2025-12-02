# Frontend Files Detailed Explanation

## Project Overview
This is a React-based frontend application for an image tampering detection system called "ForgeGuard AI". It uses Vite as the build tool, Tailwind CSS for styling, and Lucide React for icons. The application communicates with a Flask backend API to analyze images for forgery detection.

## Root Directory Files

### package.json
**Purpose:** Defines the project metadata, dependencies, and scripts.
**Key Details:**
- Project name: "forgeguard-frontend"
- Uses React 19.1.0 with Vite 7.0.4 as the build tool
- Includes Tailwind CSS 4.1.11 for styling
- Lucide React 0.525.0 for icon components
- Scripts available:
  - `dev`: Starts development server with Vite
  - `build`: Builds production bundle
  - `lint`: Runs ESLint for code quality
  - `preview`: Previews production build locally

### package-lock.json
**Purpose:** Locks exact versions of all dependencies for consistent installations across environments.
**Key Details:** Ensures that `npm install` installs the exact same dependency versions on any machine.

### index.html
**Purpose:** The main HTML template that serves as the entry point for the React application.
**Key Details:**
- Contains the root `<div id="root">` where React mounts the app
- Includes the main script tag that loads `/src/main.jsx`
- Basic HTML5 structure with proper meta tags for responsive design

### vite.config.js
**Purpose:** Configuration file for Vite build tool.
**Key Details:**
- Uses Tailwind CSS plugin for processing styles
- Minimal configuration focused on Tailwind integration
- Commented out default React plugin (replaced by Tailwind plugin)

### tailwind.config.js
**Purpose:** Configuration for Tailwind CSS framework.
**Key Details:**
- Specifies content paths for purging unused CSS (`./src/**/*.{js,jsx,ts,tsx}`)
- Uses default theme with no custom extensions
- No additional plugins configured

### eslint.config.js
**Purpose:** Configuration for ESLint code linting.
**Key Details:** (File content not shown in directory listing, but typically contains rules for React and JavaScript code quality)

### .gitignore
**Purpose:** Specifies files and directories to exclude from Git version control.
**Key Details:** Typically includes node_modules, build outputs, environment files, and IDE configurations.

### README.md
**Purpose:** Project documentation and setup instructions.
**Key Details:** Contains information about the project, installation steps, and usage guidelines.

## src/ Directory (Source Code)

### main.jsx
**Purpose:** The entry point for the React application.
**Key Details:**
- Imports and renders the root App component
- Uses React 18+ createRoot API for rendering
- Mounts the app to the DOM element with id "root"

### App.jsx
**Purpose:** The main application component containing the forgery detection dashboard.
**Key Details:**
- Implements a complete image upload and analysis interface
- Features include:
  - Drag-and-drop file upload
  - Real-time analysis progress
  - Score interpretation with color-coded results
  - Image comparison (original vs. tampered regions)
  - Technical details display
- Uses React hooks for state management (useState, useEffect)
- Makes API calls to backend `/detect` endpoint
- Displays results with overlay and heatmap visualizations
- Includes responsive design with Tailwind CSS classes

### App.css
**Purpose:** Component-specific styles for the App component.
**Key Details:** Contains custom CSS rules that complement Tailwind classes.

### index.css
**Purpose:** Global styles for the application.
**Key Details:**
- Imports Tailwind CSS base, components, and utilities
- Contains global CSS resets and custom styles

## public/ Directory (Static Assets)

### vite.svg
**Purpose:** Default Vite logo/favicon for the application.
**Key Details:** SVG icon displayed in browser tab and used as favicon.

## src/assets/ Directory

### react.svg
**Purpose:** React logo asset.
**Key Details:** SVG file that can be imported and used in components.

## Key Technologies and Architecture

### React 19.1.0
- Modern React with hooks and functional components
- Uses JSX for component templating
- State management with useState and useEffect hooks

### Vite 7.0.4
- Fast development server with hot module replacement
- Optimized production builds
- Native ES modules support

### Tailwind CSS 4.1.11
- Utility-first CSS framework
- Responsive design utilities
- Dark theme implementation with gradient backgrounds

### Lucide React 0.525.0
- Icon library providing consistent, scalable icons
- Used for UI elements like upload, analysis, and status icons

## Application Flow

1. **File Upload:** User can drag-and-drop or select image/PDF files
2. **Validation:** Client-side validation for file type and size
3. **API Communication:** FormData sent to backend `/detect` endpoint
4. **Processing:** Backend analyzes file and returns results
5. **Display:** Results shown with score interpretation, visualizations, and technical details
6. **Reset:** User can analyze another document

## Development Setup

- Install dependencies: `npm install`
- Start development server: `npm run dev`
- Build for production: `npm run build`
- Preview production build: `npm run preview`
- Lint code: `npm run lint`

## Environment Configuration

- Uses `.env.development` for development environment variables
- `VITE_API_URL` configured to point to backend API (http://localhost:5000)

This frontend application provides a modern, responsive interface for document forgery detection with real-time feedback and detailed analysis results.
