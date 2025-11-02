# Albert Szobor - Location Photos

Interactive map showing photo locations from the Albert statue area in Budapest, Hungary.

## Live Site

🌐 **View the map:** https://pvojnisek.github.io/albert-locations/

## About

This project displays 60 photographs taken on June 24, 2025, organized into 10 location clusters. Click on the red circles to view photos from each location.

## Features

- 📍 Interactive Leaflet.js map with OpenStreetMap
- 🗺️ Photos grouped into location clusters (~70m radius)
- 🖼️ Click circles to view thumbnails
- 🔍 Click images to view full-size in lightbox
- ⬅️ ➡️ Navigate images with arrow keys or on-screen buttons
- 📱 Responsive design, mobile-friendly

## Technical Details

- **Total images:** 60 JPG files (3.6 MB total)
- **Image size:** 640px max dimension, quality 70
- **Location clusters:** 10 clusters with 6 images average
- **Map library:** Leaflet.js 1.9.4
- **Base map:** OpenStreetMap tiles
- **No server required:** Pure static HTML/JS

## Files

- `index.html` - Single-page interactive map
- `clusters.json` - Location cluster data
- `images.csv` - Image metadata (filenames and GPS coordinates)
- `images/` - 60 web-optimized photographs

## License

Photos © 2025 Peter Vojnisek. All rights reserved.
