# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a React.js personal landing page for awhoof.com (Ryan Linnane's portfolio). It's a single-page application using React 15.x, Redux (minimal usage), and custom hash-based routing.

**Key Technologies:** React 15.x, Redux, Webpack 1.x, Gulp, Express.js, SCSS

## Development Commands

### Development Mode
```bash
npm install
gulp                    # Starts webpack-dev-server with HMR on port 9000
                       # Access at localhost:9000/webpack-dev-server/
```

### Production Deployment
```bash
npm install
gulp deploy            # Runs production webpack build
cd dist && npm install # Install server dependencies
node server            # Starts Express server on port 3000
```

### Individual Build Tasks
```bash
gulp clean             # Remove dist artifacts
gulp copy              # Copy public assets, server files, and index.html to dist
```

**Note:** There are no test runners or linters configured in this project.

## Architecture Overview

### Custom Hash-Based Routing
The application uses a custom hash-based routing implementation (no external router library):
- Routes: `#/about`, `#/photo`, `#/video`, `#/resume`
- Implementation in `src/app.js` using `window.location.hash` and hash change listeners
- Supports browser back button through hash change events
- Uses simple switch-case routing logic in the main component

### Component Organization
Components are organized by feature in `/src/components/`:
- **about/** - About section
- **nav/** - Left sidebar navigation with responsive dropdown
- **photo/** - Flickr gallery with modal lightbox (`photo/modal/`)
- **video/** - YouTube/Vimeo iframe embeds
- **resume/** - Resume display with download functionality
- **scroll.js** - Reusable scroll-to-top component

Each component directory contains its `.js` file, `.scss` styles, and associated assets.

### Redux State Management Pattern
Redux is configured but **minimally used** in the current implementation:
- Store setup exists in `src/app.js` with redux-persist
- Reducers and actions are mostly placeholder/empty (`src/reducers/index.js`, `src/actions/home.js`)
- Most state is managed locally in components
- The Redux infrastructure exists for future expansion if needed

### Loading State Management Pattern
The app uses a **parent-child callback pattern** for tracking async operations:
- Parent component (`app.js`) maintains an array of loading IDs
- Child components receive `pushLoading(id)` and `removeLoading(id)` callbacks as props
- Used for Photo gallery (Flickr API), Video (iframe loading), Resume (image loading)
- Loading spinner appears in nav header when any operations are pending

Example usage:
```javascript
// In parent
this.state = { loadingIds: [] }

// Child calls
this.props.pushLoading('photoGallery')
// ... async operation ...
this.props.removeLoading('photoGallery')
```

### External API Integrations
- **Photo Gallery** (`components/photo/`): Fetches from Flickr public photos API
- **Videos** (`components/video/`): Embedded YouTube and Vimeo iframes
- **Resume** (`components/resume/`): Loads external image from static.awhoof.com
- **Analytics**: Google Analytics and FullStory tracking configured in `src/index.html`

### Color Animation System
The photo modal uses ES6 generator functions for smooth color transitions (`src/lib/color.js`):
- Generator-based color pulse animation
- Uses `requestAnimationFrame` for smooth rendering
- Creates shadow effects on modal images

### Webpack Configuration
Two separate webpack configs:
- **Development** (`webpack.config.js`):
  - Hot module reloading enabled
  - Output to `dist/bundle.js`
  - Includes react-hot-loader
- **Production** (`webpack.production.config.js`):
  - Minified bundle
  - Output to `dist/public/bundle.js` (note subdirectory difference)
  - No HMR

### Responsive Design Approach
- Two-column layout: left nav panel + right content area
- Breakpoint at 767px for mobile/tablet
- Device detection in `src/lib/device.js` for conditional behavior
- Nav panel collapses to dropdown on mobile
- Flexbox-based layout with custom scrolling logic

### Server Architecture
Express server (`src/server/server.js`) for production:
- Serves static files from `/dist/public`
- Catch-all route serves `index.html` for SPA support
- Environment-aware configuration (OpenShift compatible)
- Default port 3000, configurable via env vars

## Important File Locations

- **Main entry**: `src/app.js` (root React component with routing logic)
- **HTML template**: `src/index.html` (analytics, font loading)
- **Utilities**: `src/lib/` (color.js, device.js, util.js)
- **Global styles**: `src/app.scss`
- **Build config**: `gulpfile.js`, webpack configs
- **Server**: `src/server/server.js` (separate package.json)

## Development Notes

### Photo Modal Features
The photo modal (`components/photo/modal/`) supports:
- Keyboard navigation (arrow keys for next/prev, ESC to close)
- Click navigation arrows
- Image cycling with wrap-around
- Color animation effects

### Performance Monitoring
User Timing API marks are used throughout for performance measurement. Look for `performance.mark()` calls in components.

### Building for Production
When running `gulp deploy`:
1. Assets are copied to `dist/`
2. Webpack bundles to `dist/public/bundle.js` (note: different path than dev)
3. Server files are copied to `dist/` with their own package.json
4. Must run `npm install` in `dist/` directory before starting server

### Known Configuration Quirks
- Babel config file is named `.bablerc` (typo in filename)
- Production bundle goes to `dist/public/` but dev bundle goes to `dist/`
- Server has separate package.json in `src/server/`
