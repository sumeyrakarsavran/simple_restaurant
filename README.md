<div align="center">

![Ferah: the hero, a steak and its ingredients flying into the pan](docs/screens/desktop-hero.jpg)


# ferah<span>.</span>

**A cinematic, scroll-driven website for a modern Anatolian restaurant.**

Real kitchen footage that plays as you scroll, live 3D scenes, and colour that moves with the story.

### [▶ Live demo: sumeyrakarsavran.github.io/simple_restaurant](https://sumeyrakarsavran.github.io/simple_restaurant/)

![Scrolling through the Ferah site](docs/demo.gif)

[Watch the full-quality video (MP4)](docs/demo.mp4)

`Single HTML file` · `three.js r170` · `No build step` · `Responsive` · `Reduced-motion aware`

</div>

---

## Screenshots

### The dishes

| | |
|---|---|
| ![01 The pour](docs/screens/desktop-pour.jpg) | ![02 The bake](docs/screens/desktop-bake.jpg) |
| **01 · The pour:** scroll-scrubbed footage | **02 · The bake:** 3D croissants |
| ![03 The plating](docs/screens/desktop-cake.jpg) | ![04 The last sip](docs/screens/desktop-tea.jpg) |
| **03 · The plating:** scroll-scrubbed footage | **04 · The last sip:** 3D tea set |

### Meze and the kitchen

| | |
|---|---|
| ![Meze ring](docs/screens/desktop-meze.jpg) | ![Kitchen reel](docs/screens/desktop-reel.jpg) |

### Story, menu and booking

| | |
|---|---|
| ![Story](docs/screens/desktop-story.jpg) | ![Menu](docs/screens/desktop-menu.jpg) |
| ![Visit and booking](docs/screens/desktop-visit.jpg) | ![Footer](docs/screens/desktop-footer.jpg) |

### On a phone

| Hero | Pour | Bake | Plating | Tea | Meze | Menu |
|---|---|---|---|---|---|---|
| ![](docs/screens/mobile-hero.jpg) | ![](docs/screens/mobile-pour.jpg) | ![](docs/screens/mobile-bake.jpg) | ![](docs/screens/mobile-cake.jpg) | ![](docs/screens/mobile-tea.jpg) | ![](docs/screens/mobile-meze.jpg) | ![](docs/screens/mobile-menu.jpg) |

## What it does

The page is told in chapters. Every chapter has its own colour, and the whole page blends from one to the next as you scroll.

| | Chapter | What moves |
|---|---|---|
| **Hero** | *Your table is waiting* | A large empty pan swings in from the side. As you scroll, herbs, pepper, garlic and butter rain onto a hovering steak, tomatoes, mushrooms and onion rings fly in from around it, spin and melt into the pan, and the steak lands with a splash and sizzles. There's no box and no background, and every ingredient is whole. The headline rises in line by line. |
| **01** | *Love at first pour* | A ladle of sauce poured over fresh noodles. The clip is **scrubbed by the scroll**: scroll down and it pours, scroll up and it rewinds. |
| **02** | *Butter, then more butter* | A live **3D** cutting board. Three croissants drop onto it and settle with a bounce. |
| **03** | *Every plate, a canvas* | A chef dots sauce onto a plate, again scrubbed frame by frame with the scroll. |
| **04** | *Tea, then more tea* | A live **3D** porcelain tea set. The pot and cups fly in and the lids drop into place. |
| **05** | *A little bit of everything* | A ring of meze plates orbits the headline as you pass. |
| **06** | *Made from scratch. Every single day.* | A small video card opens out into a full-screen shot of sauce bubbling in the pot. |
| | Story, menu, visit | The story text lights up word by word, the menu swaps dishes with a soft slide, and the booking card sits beside a looping pour. |

## Details

- **Cut-out hero.** The hero clip was shot on a green screen and keyed frame by frame into transparent WebP images that follow the scroll. Anything the edge of the shot cuts off is removed, so loose ingredients appear whole and fade in rather than sliding in half-cut. The second camera angle is warped onto the first so the pan never jumps, and whole ingredients cut from the clip fly in around it as separate page elements.
- **Scroll-scrubbed video.** Two clips are cut into WebP frame sequences and drawn to a canvas, so they play forwards and backwards with the scroll. Frames load only when a section is about to come into view.
- **Live 3D.** The croissants and tea set are real glTF models rendered with three.js: soft studio lighting, soft shadows, and motion tied to the scroll. Each scene is pinned to its place in the page layout, so it lines up on any screen size.
- **Calm scrolling.** Mouse-wheel scrolling is slowed a little and eased to a stop, so each scene plays out at a relaxed pace. Touch, keyboard and links scroll natively.
- **Colour that follows the story.** Each section declares its own background and text colour, and the page blends between them as you scroll. Side dots show where you are.
- **Menu.** Tabs for starters, mains, desserts and drinks, with vegan, vegetarian and spicy labels. Hovering a dish swaps the large preview.
- **Booking form.** Past dates can't be picked and Mondays (closed) are refused. The header shows "Open now" or "Closed" based on Istanbul time.
- **Accessibility.** Keyboard-friendly tabs, visible focus rings and alt text. With *reduced motion* switched on, animations stop and everything is shown at once.
- **Resilient.** If WebGL or the models fail to load, the page still reads in full.

## Run it locally

Start any static server in the project folder:

```bash
python -m http.server 5173
```

Then open `http://localhost:5173`.

To publish it, GitHub Pages is enough: **Settings → Pages**, source `main`, folder `/ (root)`.

## Tech

| | |
|---|---|
| Structure | One `index.html` with inline CSS and JavaScript, plus an `assets/` folder |
| 3D | [three.js](https://threejs.org) r170, glTF models, room-environment lighting, neutral tone mapping |
| Video | H.264 MP4 loops and WebP frame sequences, cut and encoded with ffmpeg |
| Type | Fraunces (display) and Inter (text) from Google Fonts |
| Motion | Scroll-linked progress per section, pinned sticky scenes, CSS custom properties driven from one animation loop |

## Before going live

- **The booking form isn't connected.** It shows a thank-you message, but the request isn't sent anywhere. Hook it up to a booking system or a form service.
- **The content is placeholder:** the name, address, hours and dishes. The menu has no prices, and the Instagram and map links don't point anywhere yet.
- **The 3D models load from Poly Haven's CDN.** For production, download them and serve them yourself.

## Credits

- **Footage:** [Pexels](https://www.pexels.com) videos [40995590](https://www.pexels.com/video/40995590/) (sauce over noodles), [7008581](https://www.pexels.com/video/7008581/) (plating) and [19286021](https://www.pexels.com/video/19286021/) (sauce in the pot), used under the [Pexels License](https://www.pexels.com/license/). The hero clip is AI-generated (Gemini).
- **Dish photos:** [Unsplash](https://unsplash.com), used under the [Unsplash License](https://unsplash.com/license), cut out locally.
- **3D models:** [Poly Haven](https://polyhaven.com), CC0 (croissant, wooden cutting board, tea set).
