# SVG → STL

A browser-based SVG extrusion tool. Import an SVG, set the extrusion depth in millimetres, preview the result in 3D, and export a binary STL.

## Use it

Open the GitHub Pages site, drop an SVG onto the upload area, set the extrusion depth, inspect the preview, and export the STL. Files are processed locally in the browser; they are not uploaded to a server.

## Dimensions

The tool reads explicit `width` and `height` values from the root SVG element and converts supported units to millimetres (mm, cm, in, px, pt, pc, m). The SVG `viewBox` is used to map the drawing coordinates to those physical dimensions. If dimensions are missing or use unsupported units, the tool reports an error instead of guessing.

The STL format itself does not store a unit. Exported coordinates are in millimetres.

## Important limitations

- The current implementation extrudes filled SVG paths. Stroke-only paths are not converted into solid geometry.
- SVG text should be converted to paths before import.
- Complex clipping masks, filters, CSS-dependent styling, self-intersections, and unusual compound-path hole conventions may not be represented as intended.
- Always inspect the 3D preview and the exported STL in your slicer. Check dimensions, holes, mesh integrity, and printer-bed fit before printing.

## Development

The page uses Three.js modules loaded from jsDelivr. No build step is required. GitHub Pages deploys the repository root from the `main` branch.
