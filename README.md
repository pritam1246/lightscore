# Lightscore

Play a picture as sound, right in the browser.

**Live:** https://pritam1246.github.io/lightscore/

Three ways to hear an image:

- **Color melody** – the image is split into steps (columns) and voices (rows). Hue picks a note in the chosen key and scale, brightness sets loudness (dark cells rest), saturation brightens the tone, and repeated notes are held.
- **Spectral scan** – each row of pixels drives a sine tone on a log pitch scale; brightness sets its volume, so the image is drawn into the sound's spectrogram.
- **Sonic flashlight** – move the mouse (or arrow keys, or a finger) over the image and hear the area under the beam live. Height sets register, hue picks the note, brightness sets volume, saturation brightens the tone, left/right pans, and busy detail adds hiss.

Load one of the built-in images or open, drop or paste your own. Click the image to jump; <kbd>Space</kbd> plays and pauses.

Single self-contained `index.html`, Web Audio API, no build step.
