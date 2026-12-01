# PS5 - Tom and Jerry CSS Animation

## Overview
A CSS `@keyframes` animation where **Tom** and **Jerry** move horizontally across the screen toward and away from each other in an infinite alternating loop.

## Features
- Full-viewport light blue stage (`background: lightblue`, `height: 100vh`, `overflow: hidden`).
- Both characters are positioned absolutely (`top: 30%`, `width: 200px`).
- `#tom` animates `left` from `5%` to `65%` over `3s` (`infinite alternate ease-in-out`).
- `#jerry` animates `right` from `5%` to `65%` over `3s` (`infinite alternate ease-in-out`).

## File Structure
ps5/
```text
├── index.html                       # Character images and CSS keyframe animation
├── ps5_tom-and-jerry-output.gif     # Animated GIF preview for README
├── tom-and-jerry-output.mp4         # MP4 screen recording of the animation
├── tom-and-jerry-output.mov         # Original QuickTime screen recording
└── README.md                        # Problem statement documentation
```

## How to Run
Open `index.html` directly in any web browser.

## Output

![Tom and Jerry Animation](./ps5_tom-and-jerry-output.gif)
