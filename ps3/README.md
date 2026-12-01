# PS3 - Position and Pseudo-class Interactive Button

## Overview
A demonstration of CSS positioning (`position: absolute` with `transform: translate(-50%, -50%)` centering) and the `:active` pseudo-class to toggle button size and displayed text on press/click.

## Features
- Centers `.btn` vertically and horizontally in the viewport (`100vh`).
- **Default state**: Displays `Read Info` inside a red rounded button (`padding: 10px 20px`, `font-size: 18px`).
- **Active (`:active`) state**: Expands the button (`padding: 30px 50px`, `font-size: 25px`), hides `.text` (`Read Info`), and reveals `.info-box` (`This is info`).

## File Structure
```text
ps3/
├── index.html         # Button markup and embedded CSS
├── before-click.png   # Screenshot of default state ("Read Info")
├── after-click.png    # Screenshot of :active state ("This is info")
└── README.md          # Problem statement documentation
```

## How to Run
Open `index.html` in a web browser and click and hold the `Read Info` button to see the `:active` state.

## Output

### Before Click
![Before Click](./before-click.png)

### After Click (`:active`)
![After Click](./after-click.png)
