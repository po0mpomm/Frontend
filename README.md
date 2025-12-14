# Auth Page with Hyperspeed Background

A modern authentication page with an animated Hyperspeed background effect built with React and Three.js.

## Features

- Modern, clean login form design
- Animated Hyperspeed background using Three.js
- Responsive design
- Password visibility toggle
- Remember me checkbox
- Google sign-in button styling

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to the URL shown in the terminal (usually `http://localhost:5173`)

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
Auth Page/
├── src/
│   ├── components/
│   │   ├── Login.jsx          # Login form component
│   │   └── Login.css          # Login form styles
│   ├── Hyperspeed/
│   │   ├── Hyperspeed.jsx    # Hyperspeed background component
│   │   └── Hyperspeed.css     # Hyperspeed styles
│   ├── App.jsx                # Main app component
│   ├── App.css                # App styles
│   ├── main.jsx               # Entry point
│   └── index.css              # Global styles
├── index.html                 # HTML template
├── package.json               # Dependencies
└── vite.config.js            # Vite configuration
```

## Technologies Used

- React 18
- Vite
- Three.js
- Postprocessing (for visual effects)

## Notes

This is a frontend-only implementation. The form does not have backend functionality - it's purely for UI/UX demonstration.


