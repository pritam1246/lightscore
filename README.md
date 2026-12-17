# Lightscore

Play a picture as sound, right in the browser.

**Live:** https://pritam1246.github.io/lightscore/

Three ways to hear an image:

- **Color melody** – the image is split into steps (columns) and voices (rows). Hue picks a note in the chosen key and scale, brightness sets loudness (dark cells rest), saturation brightens the tone, and repeated notes are held.
- **Spectral scan** – each row of pixels drives a sine tone on a log pitch scale; brightness sets its volume, so the image is drawn into the sound's spectrogram.
- **Sonic flashlight** – move the mouse (or arrow keys, or a finger) over the image and hear the area under the beam live. Height sets register, hue picks the note, brightness sets volume, saturation brightens the tone, left/right pans, and busy detail adds hiss.

**Downloads:** *Download video* saves the image with its sound as a video (MP4 where the browser supports it, otherwise WebM), with the playhead and live spectrum drawn in. *Download sound* saves a stereo WAV. In Flashlight mode, press *Record*, explore, then *Stop* to download that take either way. Video is captured in real time, so keep the tab open while it records.

Load one of the built-in images or open, drop or paste your own. Click the image to jump; <kbd>Space</kbd> plays and pauses.

## Letters

[`letters.html`](https://pritam1246.github.io/lightscore/letters.html) turns the *shape* of any written symbol into sound. The glyph's outline is traced as one closed curve z(t) = x(t) + i·y(t). Its Fourier series is played as stereo sound (left = x, right = y), so an XY oscilloscope draws the letter back. It ships with 13 scripts:

- **Living:** Latin, Greek, Devanagari, Bengali
- **Historical:** Phoenician, Brahmi, Runic, Ogham, Linear B, Egyptian hieroglyphs, Cuneiform, Glagolitic, Tifinagh

You can also type any text, draw an invented glyph, or upload photos of inscriptions. Exports are a WAV and a CSV of shape descriptors. See [RESEARCH.md](RESEARCH.md) for the math and the research plan.

Self-contained HTML pages (`index.html`, `letters.html`), Web Audio API, no build step.
