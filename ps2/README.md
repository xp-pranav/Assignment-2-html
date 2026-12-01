# PS2 - Responsive Movie Cards

## Overview
A responsive movie showcase grid built with HTML and CSS Flexbox, displaying 6 movie cards with poster images, titles, ratings, and interactive `Book Now` buttons.

## Features
- Dark-themed page (`#2f2b2b` background) with a centered flex container (`max-width: 1400px`, `flex-wrap: wrap`, `gap: 25px`).
- Six white cards (`.box1`) with rounded corners, subtle box shadows, `250px` cover-fitted poster images, ratings, and hover-enabled `Book Now` buttons.
- Responsive breakpoint at `@media (max-width: 600px)` adjusting padding and card width (`100%` up to `350px`).

## File Structure
```text
ps2/
├── index.html              # Movie cards markup and embedded CSS
├── movie-cards-output.png  # Rendered output screenshot
└── README.md               # Problem statement documentation
```

## How to Run
Open `index.html` directly in any web browser.

## Output
![Movie Cards Output](./movie-cards-output.png)
