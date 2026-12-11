# profquantomanca

A classroom timer for interactive whiteboards ("quanto manca?" is Italian for "how much time is left?").

The screen shows, from top to bottom: start time, current time, time remaining (with a progress bar), total duration and end time. Changing any value updates the others. It also has a notes panel you can write on by hand (finger or stylus) or with the keyboard, and a custom message shown when time is up (default: "Consegnare").

The interface is in Italian.

## How it works

- A single static file, `index.html`: no build step, no dependencies, no network requests.
- Runs offline too: copy the file to a USB stick and open it in the whiteboard's browser.
- Settings, notes and the end message are kept in the browser's `localStorage`, so reloading the page does not lose a running timer.
- Designed to work on older Android browsers built into whiteboards.
- Built-in instructions in Italian (question mark button, bottom left).
- Settings panel (button bottom right): show or hide each element (start, current time, remaining time, progress bar, duration, end) and resize each one from 50% to 140%.
- Backgrounds: gradients plus four illustrated landscapes (forest, aquarium, mountains, sky/space), each in a dark and a light version. Light mode uses soft coloured gradients, never pure white. Optional animation.
- Languages: Italian, English, French, Spanish, German and Arabic (right-to-left). Up to two languages can be shown side by side (globe button, bottom right). A few Italian dialects are hidden in the menu as an easter egg.

## Download

The download button (bottom right) links to the versioned copy in `dist/`, e.g. `dist/profquantomanca_v1.11.html`, which is identical to `index.html`.

## Deployment

Hosted on Vercel as a static site (Framework preset: Other, no build command). Every push to `main` deploys automatically.

## Version

1.11
