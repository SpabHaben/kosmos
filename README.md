# KOSMOS · Saturn

[Explore the live site](https://kosmos.spabhaben.men/?lang=en) · [Open the orbital map](https://kosmos.spabhaben.men/?lang=en#system)

A scroll-driven journey through Saturn’s neighborhood in ten chapters. Start beneath the rings on a mountain ridge, trace the Solar System’s place in the Milky Way, and follow Cassini through its final orbits.

## Explore the planets

In the **Milky Way** chapter, select the **Solar System** marker. Choose any of the eight planets by clicking its globe, name, or orbit. The camera moves in for a closer look while the planet’s profile, mean distance from the Sun, and orbital period come into view.

Try starting with Jupiter and scrolling toward Saturn. Both planets share the frame as the camera travels between them.

| Action | Controls |
| --- | --- |
| Move between chapters | Scroll, swipe, or press ↑ or ↓ |
| Travel between planets in close-up | Scroll, swipe, or use the arrow keys |
| Return to the map | Select **All orbits** or press Esc |
| Jump to the first or last chapter | Home or End |
| Switch languages | Select RU or EN in the header |
| Toggle ambient audio | Select the waveform in the header |

The map uses simplified distances and planet sizes for readability. Orbital positions are illustrative and do not track the planets in real time.

## Run locally

This repository contains the static build. With Python 3 installed, run the following command in the directory containing `index.html`.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [the local site](http://127.0.0.1:8000/?lang=en) or go straight to [the orbital map](http://127.0.0.1:8000/?lang=en#system).

## How it works

Three.js and WebGL 2 render the planets and Saturn’s rings. GSAP ScrollTrigger and Lenis synchronize the camera with scrolling. Browsers without WebGL 2 use pre-rendered images. The site respects the system’s reduced-motion preference.

## Credits

Planetary data comes from [NASA](https://science.nasa.gov/solar-system/planets/). Textures from [Solar System Scope](https://www.solarsystemscope.com/textures/) were adapted for monochrome rendering under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [credits.txt](credits.txt) for additional sources and licenses.
