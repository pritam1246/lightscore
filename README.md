# Lightscore

Play a picture as sound, right in the browser.

**Live:** https://pritam1246.github.io/lightscore/

The image is read left to right like a score. Two readings:

- **Color melody** – the image is split into steps (columns) and voices (rows). Hue picks a note in the chosen key and scale, brightness sets loudness (dark cells rest), saturation brightens the tone, and repeated notes are held.
- **Spectral scan** – each row of pixels drives a sine tone on a log pitch scale; brightness sets its volume, so the image is drawn into the sound's spectrogram.

Load one of the built-in images or open, drop or paste your own. Click the image to jump; <kbd>Space</kbd> plays and pauses.

Single self-contained `index.html`, Web Audio API, no build step.
