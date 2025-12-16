# Icon Files Required

The following icon files need to be created from the logo.png file:

## Required Files:
1. **logo.png** - Main logo (already provided by client)
2. **favicon.ico** - 16x16, 32x32, 48x48 multi-resolution ICO file
3. **favicon-16x16.png** - 16x16 PNG
4. **favicon-32x32.png** - 32x32 PNG
5. **apple-touch-icon.png** - 180x180 PNG for iOS
6. **icon-192.png** - 192x192 PNG for Android/PWA
7. **icon-512.png** - 512x512 PNG for PWA splash screens

## How to Generate:

### Using an online tool:
1. Visit https://realfavicongenerator.net/
2. Upload the logo.png file
3. Adjust settings for optimal display
4. Download the generated package
5. Extract and place files in the assets/ directory

### Using ImageMagick (command line):
```bash
# Install ImageMagick if not already installed
# brew install imagemagick (macOS)
# apt-get install imagemagick (Linux)

# Generate different sizes from logo.png
convert logo.png -resize 16x16 favicon-16x16.png
convert logo.png -resize 32x32 favicon-32x32.png
convert logo.png -resize 180x180 apple-touch-icon.png
convert logo.png -resize 192x192 icon-192.png
convert logo.png -resize 512x512 icon-512.png

# Create favicon.ico with multiple sizes
convert logo.png -resize 16x16 temp-16.png
convert logo.png -resize 32x32 temp-32.png
convert logo.png -resize 48x48 temp-48.png
convert temp-16.png temp-32.png temp-48.png favicon.ico
rm temp-*.png
```

## Color Palette from Logo:
- Primary Orange: #FF6B35
- Dark Background: #1A1A1A
- Text Light: #E0E0E0

Note: The favicon.svg and logo.svg files have been created as fallbacks, but the PNG versions should be used when available.