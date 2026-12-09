<div align="center">

# Animated ASCII Portrait — Local Studio

**A cinematic, private, browser-based ASCII portrait studio.**

[![HTML](https://img.shields.io/badge/HTML-Canvas-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML/Element/canvas)
[![CSS](https://img.shields.io/badge/CSS-Responsive-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-7CBB37)](LICENSE)

Turn a photo into a living portrait made of glowing ASCII characters.  
Breathe, blink, follow the cursor, export frames, save portable projects, and customize the render — entirely inside the browser.

[Quick Start](#quick-start) · [Fork Improvements](#fork-improvements) · [Controls](#controls) · [Screenshots](#screenshots) · [Privacy](#privacy) · [Credits](#credits)

</div>

---

## Screenshots

<table>
<tr>
<td width="50%" align="center">

**Welcome studio**

<img src="img/mainpage.png" alt="Animated ASCII Portrait welcome studio" width="100%">

</td>
<td width="50%" align="center">

**Photo loaded**

<img src="img/addimg.png" alt="Animated ASCII Portrait with a loaded photo" width="100%">

</td>
</tr>
</table>

<p align="center">
  <img src="img/welcome-screen.png" alt="Professional welcome and control layout" width="49%">
  <img src="img/portrait-workspace.png" alt="Portrait workspace after image loading" width="49%">
</p>

## Why this project is different

- **Zero server or account required** — open the HTML file and start creating.
- **Your image stays local** — processing happens with browser Canvas APIs.
- **No framework or build step** — plain HTML, CSS, and JavaScript.
- **Portable export** — download an image or a complete `.js` portrait project.
- **Cinematic rendering** — reveal animations, glow, grain, dust, breathing, hair movement, ripples, and blinking eyes.
- **Accessible motion controls** — system reduced-motion support plus a manual motion toggle.

## Quick Start

1. Clone or download this repository.
2. Open `index.html` in a modern browser.
3. Choose a photo or drag and drop one onto the page.
4. Press **C** to calibrate the left eye, right eye, and chin.
5. Press **D** to inspect alignment guides.
6. Use **S** to export the current frame as PNG.

```bash
git clone https://github.com/ghaithrb/animated-ASCII-portrait.git
cd animated-ASCII-portrait
```

Then open `index.html`. No `npm install`, server, or build process is required.

## Fork Improvements

This fork extends the original experience with a more polished and practical local studio workflow:

- Professional glass-style toolbar and welcome layout
- Fully connected toolbar buttons instead of keyboard-only actions
- Adjustable character detail with the **Character size** slider
- Manual **Motion on / Motion off** control
- Dark and paper rendering modes with persistent preferences
- Improved image validation and a clear 20 MB upload limit
- Portable `my-portrait.js` project download directly from the browser
- Automatic toolbar activation after a photo loads
- Reusable date-stamped PNG export filenames
- Keyboard input protection while typing or using sliders
- Responsive layouts for desktop and mobile screens
- Improved dialog, toast, focus, and accessibility behavior
- Removal of remote font loading so the interface has no external font dependency
- Updated documentation and visual previews

## Controls

| Action | Result |
|---|---|
| `Open photo` / drag and drop | Load a JPG, PNG, WebP, or supported browser image |
| Character size slider | Adjust character density and render detail |
| `C` / Set face | Calibrate eye and face positions |
| `D` / Guides | Show and hide alignment guides |
| `T` | Switch between dark and paper themes |
| `R` / Replay | Replay the cinematic reveal |
| `S` / Export PNG | Download the current canvas frame |
| Save portrait | Download `my-portrait.js` with image and settings |
| Motion toggle | Enable or disable ambient movement |
| `?` | Open the help dialog |
| `Esc` | Cancel face calibration or close dialogs |
| Mouse move | Spotlight and eyes follow the pointer |
| Click / tap | Create a spreading ripple |

## Make it permanent

Browsers cannot reliably read arbitrary local files without an embedded source. This repository includes a Node-based helper that bakes an image into a JavaScript file.

```bash
node tools/embed-photo.js my-photo.jpg
```

This creates `my-portrait.js` in the project root. Open `index.html` and press **C** to calibrate it.

Alternatively, after loading and calibrating a photo, use **Save portrait** to download a portable project directly from the browser.

> `my-portrait.js` and personal photo files are intentionally excluded from Git. Do not publish them if you want the portrait to remain private.

## Fine-tuning

All calibration values use normalized photo coordinates:

- `x: 0` is the left edge; `x: 1` is the right edge.
- `y: 0` is the top; `y: 1` is the bottom.

| Setting | Purpose |
|---|---|
| `eyes` | Eye centers and sizes for blinking and gaze |
| `face` | Main face oval |
| `wind` | Hair movement direction |
| `body` | Clothing polygon for breathing instead of wind motion |
| `hand` | Visible hand polygon |
| `fingers` | Finger lines for lighting and texture |

The settings live in `portrait.js`, or in the generated `my-portrait.js`.

## Tips for high-quality results

- Use a clear portrait with the face centered.
- Prefer 700–1200 px wide source images.
- Use even lighting and strong face/hair separation.
- Plain, bright backgrounds usually produce cleaner cutouts.
- PNG or transparent cutout images work especially well.
- Use **Guides** while calibrating face and eye positions.

## Project Structure

| Path | Description |
|---|---|
| `index.html` | Application entry point and studio interface |
| `style.css` | Responsive layout, themes, toolbar, dialogs, and effects |
| `animated-ascii.js` | Image processing, rendering, animation, and interactions |
| `portrait.js` | Default portrait settings without embedded photo data |
| `my-portrait.js` | Optional generated portrait project with a private photo |
| `tools/embed-photo.js` | Node helper that creates a portrait project |
| `img/` | Screenshots used by this documentation |

## Privacy

- Photos are decoded and rendered locally in the browser.
- Uploaded photos are not sent to a server by this project.
- No analytics or image upload service is included.
- `my-portrait.js` may contain the photo encoded as Base64 and should be treated as private.
- The browser stores only UI preferences such as theme and motion state.

## Browser Support

Tested with modern Chromium-based browsers, Firefox, and Safari. Direct `file://` use is supported for the default experience.

## License

This fork remains released under the [MIT License](LICENSE).

## Credits

- **Original project and concept:** [@aiwithaarzoo](https://www.instagram.com/aiwithaarzoo/) — creative inspiration and original ASCII portrait implementation.
- **Fork maintainer and studio enhancements:** [Ghaith Rb](https://github.com/ghaithrb) — interface redesign, added controls, exports, accessibility improvements, and documentation.

Contributions, feedback, and pull requests are welcome.
