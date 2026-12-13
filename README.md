# Light Clock: why moving clocks tick slower

An interactive simulation of **time dilation** from special relativity, built with plain HTML, CSS and JavaScript.

**▶ [Try it live](https://gojiradarpan.github.io/light-clock/)**

## The idea

A light clock is two mirrors with a pulse of light bouncing between them. One trip up and back down = one tick.

The simulation shows two identical clocks side by side:

- **On the platform:** the clock stands still, so the light goes straight up and down.
- **On the train (seen from the platform):** the clock moves sideways, so the light follows a slanted zig-zag path.

Light always moves at the same speed, however fast we are moving. The light can't speed up to cover that longer path, so it takes more time to reach the top mirror. That means the moving clock ticks slower.

## How to use it

- Drag the **TRAIN SPEED** slider (0–99% of the speed of light).
- Watch the two tick counters drift apart.
- The result line shows how fast the train clock runs compared with the platform clock.
- Press **RESET** to set both counters back to zero.

## The maths

The train clock's ticks are slowed by:

    train clock speed = √(1 − v²/c²)

where `v` is the train's speed and `c` is the speed of light. At 60% of light speed, the train clock runs at 80% of the platform clock's speed.

## Files

| File | What it does |
|------|--------------|
| `index.html` | Page layout: slider, two canvases, tick counters |
| `style.css` | Styling and colours |
| `script.js` | Animation loop, light path and tick counting |
| `light_clock_time_dilation.html` | Earlier single-file version |

## Run it locally

No install needed. Clone the repo and open `index.html` in a browser.

## Author

Darpan Bhandari · [Portfolio](https://gojiradarpan.github.io/my-website/projects/personal-projects/)
