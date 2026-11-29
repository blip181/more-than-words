# Beyond the Screen — More Than Words

A responsive, static editorial-style blog about how video games teach players through environments, mechanics, and designed situations.

## Publish with GitHub Pages

1. Create a new GitHub repository (for example, `more-than-words-blog`).
2. Upload **all files and folders** from this project to the repository's root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. The public URL will appear in the Pages settings.

No build step, framework, or package installation is required.

## Add in-game screenshots and GIFs

No generated artwork is included. The site deliberately uses empty media frames until you add authentic in-game captures.

Place your own screenshots or GIFs in `assets/images/` using these exact filenames:

| Filename | Game / placement |
|---|---|
| `hero-celeste.gif` | Celeste hero image |
| `celeste.gif` | Celeste case study |
| `hollow-knight.gif` | Hollow Knight case study |
| `portal.gif` | Portal case study |

GIF files are supported. You can also use `.jpg`, `.png`, or `.webp`; if you change an extension, update the matching `src` in `index.html`.

Use screenshots or clips you have permission to use, and credit the source where appropriate. The image frames are intentionally not filled with stock art or generated illustrations.

## Customize

- `index.html` — article content, links, and image filenames.
- `style.css` — colors, typography, spacing, and responsive layout.
- `script.js` — reading progress and mobile navigation.

The page uses Google Fonts (Playfair Display, DM Sans, DM Mono). If you prefer not to load fonts from Google, remove the font imports in `style.css`; the site will fall back to system fonts.
