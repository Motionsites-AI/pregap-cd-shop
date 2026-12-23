# Pregap CD Shop

A scroll-driven CD shop for **pregap**, a fictional CD label:
- it opens on a silver CD player in a misty forest, under the big mixed-letter title "Pre Gap";
- scroll, or click "Press play", and a film plays frame by frame with the scroll: the camera pulls back and the girl in the meadow lifts the player towards the lens;
- the film lands on the shop: a 3D holographic CD spins on the left with a ribbon of text circling it, and you can drag it or flick it with the wheel;
- beside it are the album title, the track list, the artist and an "Add to bag" button: adding a disc flies it into a 3D jewel case, the lid snaps shut and the next disc slides in;
- every text change arrives as coarse pixel blocks that sharpen into letters.

One HTML file with inline CSS and JavaScript (three.js, no build step). The full site, its pictures and films, and the prompt that builds it are in this repository.

<p><img src="docs/cover.jpg" width="820" alt="Pregap CD Shop: a silver CD player in a misty forest with a woman sitting in the grass behind it, under the words Pre Gap"></p>

▶ [See it live on MotionSites](https://motionsites.ai/design/cd-shop)

## Run it

```bash
git clone https://github.com/Motionsites-AI/pregap-cd-shop.git
cd pregap-cd-shop
python3 -m http.server 8000
```

Then open http://localhost:8000. It needs a local server (not a double-clicked file), because the page fetches its films and album covers.

## Build your own with an agent

Open Claude Code, Codex or Cursor in an empty folder and say:

> Read https://github.com/Motionsites-AI/pregap-cd-shop/blob/main/PROMPT.md and follow it.

Swap in your own film, pictures and albums and you get the same shop for your records.

## What's inside

| | |
|---|---|
| `index.html` | The finished site, with its fonts built in |
| `PROMPT.md` | The prompt that builds it, with every size, colour, timing and asset spelled out |
| `assets/intro.jpg` | The opening picture: the CD player in the misty forest (2688 × 1512) |
| `assets/film.mp4` | The film the scroll plays, frame by frame (1920 × 1080, 121 frames) |
| `assets/shop.jpg` | The blurred meadow behind the shop (2688 × 1512) |
| `assets/loop.mp4` | The quiet loop that plays behind the shop at the end (1280 × 720, 8 s) |
| `assets/cover-glass-pearl.jpg` | The cover of the first album, Glass Pearl (both covers are 1024 × 1024) |
| `assets/cover-dense-cities.jpg` | The cover of the second album, Dense Cities |
| `docs/cover.jpg` | The picture above |

The only outside script is [three.js](https://threejs.org) 0.170.0, loaded from jsDelivr.

## More like this

Pregap CD Shop is one of 1,000+ prompts, 3D sites and templates on [MotionSites](https://motionsites.ai).

## License

MIT, code and pictures included.
