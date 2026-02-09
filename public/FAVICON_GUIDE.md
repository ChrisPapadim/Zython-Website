# B&W Favicon Guide

## Current Favicon

The website now uses a custom B&W favicon:
- **SVG Version**: `/public/favicon.svg` (modern browsers)
- **PNG Version**: `/public/favicon.png` (fallback for older browsers)

## Favicon Design

The current favicon features:
- Deep blue background (#1e3a8a) matching the B&W brand
- White "B&W" text in bold
- Rounded corners for a modern look

## Creating a PNG Version

If you want to create a PNG version of the favicon (for better compatibility):

### Option 1: Online Tools
1. Visit https://cloudconvert.com/svg-to-png or https://convertio.co/svg-png/
2. Upload `favicon.svg`
3. Set size to 32x32 or 64x64 pixels
4. Download and save as `favicon.png` in the `/public/` folder

### Option 2: Using ImageMagick (if installed)
```bash
convert -background none -size 64x64 favicon.svg favicon.png
```

### Option 3: Using Inkscape (if installed)
```bash
inkscape favicon.svg --export-filename=favicon.png --export-width=64 --export-height=64
```

## Customizing the Favicon

To customize the favicon design, edit `/public/favicon.svg`:
- Change colors: Modify the `fill` attributes
- Change text: Modify the text content
- Add graphics: Add SVG shapes, paths, or images
- Change size: The viewBox is set to 100x100, adjust as needed

## Recommended Sizes

For best compatibility, create multiple sizes:
- 16x16 pixels (standard)
- 32x32 pixels (standard)
- 64x64 pixels (high DPI)
- 180x180 pixels (Apple touch icon)
- 192x192 pixels (Android)

## Apple Touch Icon

To add an Apple touch icon, create `apple-touch-icon.png` (180x180px) in `/public/` and add this to `BaseHead.astro`:
```html
<link rel="apple-touch-icon" href="/apple-touch-icon.png" />
```
