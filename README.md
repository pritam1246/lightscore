# Lightscore

Play a picture as sound, right in the browser.

**Live:** https://pritam1246.github.io/lightscore/

Three ways to hear an image:

- **Color melody** – the image is split into steps (columns) and voices (rows). Hue picks a note in the chosen key and scale, brightness sets loudness (dark cells rest), saturation brightens the tone, and repeated notes are held.
- **Spectral scan** – each row of pixels drives a sine tone on a log pitch scale; brightness sets its volume, so the image is drawn into the sound's spectrogram.
- **Sonic flashlight** – move the mouse (or arrow keys, or a finger) over the image and hear the area under the beam live. Height sets register, hue picks the note, brightness sets volume, saturation brightens the tone, left/right pans, and busy detail adds hiss.

**Downloads:** *Download video* saves the image with its sound as a video (MP4 where the browser supports it, otherwise WebM), with the playhead and live spectrum drawn in. *Download sound* saves a stereo WAV. In Flashlight mode, press *Record*, explore, then *Stop* to download that take either way. Video is captured in real time, so keep the tab open while it records.

Load one of the built-in images or open, drop or paste your own. Click the image to jump; <kbd>Space</kbd> plays and pauses.

Single self-contained `index.html`, Web Audio API, no build step.
