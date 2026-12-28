# 🚀 Fly to Space

**Six chapters. One continuous scroll from Earth to deep space and back.**

Watch the Moon slip behind Earth, follow the spiral arms of a galaxy, then catch a tethered astronaut at work. Fly to Space pairs short astronomy lessons with animated scenes you can pause and study.

![Fly to Space homepage with the Moon orbiting a sunlit Earth against a field of stars](preview.jpg)

[Quick start](#quick-start) · [Tour](#tour) · [Customize](#customize) · [Publish](#publish)

## Quick start

1. Extract the complete website ZIP and keep the files together.
2. Open **`index.html`** in a modern browser with WebGL enabled.
3. Select **Start exploring** or scroll down. Use the top menu to jump between chapters.

The site runs locally with no build step, API key, or database. If your browser restricts local files, open a terminal in the extracted folder and run this command with Python 3 installed.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Visit [localhost:8000](http://localhost:8000). Press **Ctrl+C** in the terminal to stop the server.

> **Using the single-file update?** Place `Fly-to-Space.html` in your original website folder alongside `style.css`, `motion.js`, and the assets. Open that HTML file to see the scrolling edition.

## Tour

| Chapter | Watch for | Explore |
| --- | --- | --- |
| 01 · Home | The Moon crossing a rotating Earth | Where does space begin? |
| 02 · Galaxies | 52,000 points tracing spiral arms | Why does the Milky Way look like a band? |
| 03 · Deep Space | A bright disk around a black hole | How do astronomers detect invisible objects? |
| 04 · Astronauts | A hatch opening for a spacewalk | Why do orbiting crews float? |
| 05 · Spacecraft | A winged shuttle drifting in orbit | How do rockets work in a vacuum? |
| 06 · Satellites | Sunlight catching solar panels | How does a phone find its position? |

**Try this** — Stay in the Astronauts chapter for 18 seconds to see a complete maintenance cycle. Use the pause button in the header to freeze the scene. If your device requests reduced motion, the site starts paused. Select play to animate it.

The scenes illustrate scientific ideas. Sizes, distances, and orbital speeds are simplified for the screen.

## Customize

The scrolling edition uses HTML, CSS, JavaScript, Canvas 2D, and Three.js. Search for these names in your editor to find the relevant code.

| To change | Look in | Search for |
| --- | --- | --- |
| Chapter text | `index.html` | `class="chapter"` |
| Stars, meteors, and the Moon’s orbit | `index.html` | `function space(t)` |
| Spiral arms and disk particles | `index.html` | `function cloud(` |
| Spacewalk timing and spacecraft motion | `index.html` | `function animate(t)` |
| Earth rotation and pause controls | `motion.js` | `function render()` and `function controls()` |
| Colors and mobile layout | `style.css` | `#bcff78` and `@media` |
| Header logo and browser tab icon | `logo.svg` | Replace the SVG using the same filename |

**Example** — To slow the Moon to half speed, change `let a=t*.32+.18` to `let a=t*.16+.18` inside `space(t)`. Save and refresh.

Keep the Earth canvas first in the HTML. The shared `motion.js` script draws Earth on the first canvas it finds.

## Publish

Upload the extracted files to a static host with `index.html` at the site root. Preserve filenames and capitalization. The original six-page edition is also included, starting at `original-index.html`.

If the 3D scenes appear blank, check that WebGL and hardware acceleration are available in your browser. If the styling or Earth is missing, check that `style.css` and `motion.js` are beside the homepage.

## Credits

- [Three.js](https://threejs.org/) powers the 3D scenes and supplies the Earth and Moon textures through its examples. The bundled library includes its MIT license in `index.html`.
- [Space Grotesk](https://github.com/floriankarsten/space-grotesk) supplies the display typeface. See [OFL.txt](OFL.txt) for the font license.
- [NASA Image and Video Library](https://images.nasa.gov/) supplied the photographs used in the original edition.
