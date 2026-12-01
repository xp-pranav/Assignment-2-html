# PS5 - Tom and Jerry CSS Animation

## Overview
A CSS `@keyframes` animation where **Tom** and **Jerry** move horizontally across the screen toward and away from each other in an infinite alternating loop.

## Features
- Full-viewport light blue stage (`background: lightblue`, `height: 100vh`, `overflow: hidden`).
- Both characters are positioned absolutely (`top: 30%`, `width: 200px`).
- `#tom` animates `left` from `5%` to `65%` over `3s` (`infinite alternate ease-in-out`).
- `#jerry` animates `right` from `5%` to `65%` over `3s` (`infinite alternate ease-in-out`).

## File Structure
```text
ps5/
├── index.html                 # Character images and keyframe animation CSS
├── tom-and-jerry-output.mp4   # Playable MP4 screen recording of the animation
├── tom-and-jerry-output.mov   # Original QuickTime screen recording
└── README.md                  # Problem statement documentation
```

## How to Run
Open `index.html` directly in any web browser.

## Output
<video controls autoplay loop muted playsinline width="100%" preload="metadata">
  <source src="./tom-and-jerry-output.mp4" type="video/mp4">
  <source src="./tom-and-jerry-output.mov" type="video/quicktime">
  Your browser does not support the video tag. Watch the recording: <a href="./tom-and-jerry-output.mov">tom-and-jerry-output.mov</a>
</video>
