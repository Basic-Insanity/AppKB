# Tips System for LaunchPad

This folder contains the tip content and images that are displayed in the LaunchPad UI.

## Folder Structure

```
tips/
├── tips.json              # Master list of all tips
├── images/
│   ├── power-button.png   # Power button guide
│   ├── privacy.png        # Privacy settings guide
│   ├── shutdown.webp      # Shutdown animation
│   └── vpn.png            # VPN security guide
└── README.md              # This file
```

## How It Works

1. **tips.json** contains the master list of all tips
2. Each tip references an image URL in the `images/` folder
3. LaunchPad fetches `tips.json` automatically when the app starts
4. Tips rotate every 30 seconds or can be manually navigated
5. Users can click the fullscreen button (⛶) to view tips at full size

## Adding New Tips

### Step 1: Create Your Image
- Design at 650×350px (or larger, maintains aspect ratio)
- Export as PNG or GIF
- Compress to <500KB
- Save as `descriptive-name.png` (lowercase, hyphens, no spaces)

### Step 2: Upload Image
1. Add your image to the `tips/images/` folder
2. Use the GitHub web interface or command line
3. Keep filenames lowercase and use hyphens: `power-button.png`

### Step 3: Edit tips.json
Add an entry to the tips array:

```json
{
  "title": "Your Tip Title",
  "description": "Description of your tip...",
  "imageUrl": "https://raw.githubusercontent.com/Basic-Insanity/AppKB/main/tips/images/your-image.png",
  "imageAlt": "Alt text for accessibility",
  "imageMaxWidth": 650,
  "imageMaxHeight": 350
}
```

### Step 4: Commit and Push
- Commit changes to main branch
- Changes take effect within 5 minutes (cache TTL)

## Image Guidelines

- **Format**: PNG for graphics, GIF for animations, avoid JPG for infographics
- **Size**: Upload at 650×350px or larger (scales down automatically)
- **Quality**: High contrast, readable text (16px+ font size minimum)
- **File Size**: Keep under 500KB for faster loading
- **Naming**: Use lowercase with hyphens: `my-image.png`

## Tips Without Images

Tips can have no image - just provide `null` for `imageUrl`:

```json
{
  "title": "Windows Updates",
  "description": "Keep your system secure with regular updates...",
  "imageUrl": null,
  "imageAlt": null,
  "imageMaxWidth": 350,
  "imageMaxHeight": 350
}
```

## Tips.json Schema

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| title | string | Yes | Tip title (max 50 chars recommended) |
| description | string | Yes | Detailed description of the tip |
| imageUrl | string or null | No | GitHub raw URL to image, or null |
| imageAlt | string or null | No | Alt text for accessibility |
| imageMaxWidth | number | Yes | Maximum display width in pixels (default 650) |
| imageMaxHeight | number | Yes | Maximum display height in pixels (default 350) |

## URL Format

Always use the raw GitHub URL format:
```
https://raw.githubusercontent.com/Basic-Insanity/AppKB/main/tips/images/filename.png
```

Do NOT use:
- `github.com/...` (this is the web interface)
- `github.com/.../blob/...` (this includes HTML)
- Use only the RAW content URL

## Troubleshooting

**Tip not showing?**
- Verify tips.json is valid JSON (use JSONLint)
- Check image URL is correct and in raw format
- Ensure image file exists in GitHub

**Image not loading?**
- Check URL is pointing to raw.githubusercontent.com
- Verify image file name matches URL exactly (case-sensitive)
- Ensure image file is committed and pushed

**Changes not appearing?**
- LaunchPad caches for 5 minutes - wait or restart app
- Check you're editing the main branch

## Examples

### Image with Infographic
```json
{
  "title": "Security Best Practices",
  "description": "Learn the top 5 ways to keep your computer secure from threats.",
  "imageUrl": "https://raw.githubusercontent.com/Basic-Insanity/AppKB/main/tips/images/security-guide.png",
  "imageAlt": "Infographic showing 5 security best practices",
  "imageMaxWidth": 650,
  "imageMaxHeight": 350
}
```

### Image with Animated GIF
```json
{
  "title": "Using Windows Settings",
  "description": "Watch a quick demonstration of how to find and use Windows Settings.",
  "imageUrl": "https://raw.githubusercontent.com/Basic-Insanity/AppKB/main/tips/images/settings-demo.gif",
  "imageAlt": "Animation of Settings app navigation",
  "imageMaxWidth": 650,
  "imageMaxHeight": 350
}
```

### Text-Only Tip
```json
{
  "title": "Pro Tip",
  "description": "Always save your work before restarting your computer to avoid losing unsaved changes.",
  "imageUrl": null,
  "imageAlt": null,
  "imageMaxWidth": 350,
  "imageMaxHeight": 350
}
```

## Related Documentation

For more details, see:
- LaunchPad TIPS-QUICK-START.md
- LaunchPad TIPS-IMPLEMENTATION-GUIDE.md
- LaunchPad TIPS-IMAGE-SIZING-GUIDE.md
- LaunchPad TIPS-FULLSCREEN-GUIDE.md
