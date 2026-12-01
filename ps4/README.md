# PS4 - Responsive Footer

## Overview
A responsive website footer built using **CSS Grid** (`grid-template-areas`) and **Flexbox**, featuring a brand logo panel, four categorized link columns, and a bottom legal/locale bar.

## Features
- **Desktop Layout**:
  - Two-row grid (`"logo links"` / `"bottom bottom"`) with a `1fr 2fr` column split.
  - `.links` uses a 4-column CSS Grid (`Shop`, `Sell`, `About`, `Help`).
  - `.bottom` uses Flexbox (`justify-content: space-between`) for locale (`India | English | INR`) and copyright/legal links.
- **Mobile Layout (`@media (max-width: 650px)`)**:
  - Reorders grid areas vertically (`"links"` -> `"logo"` -> `"bottom"`).
  - Collapses `.links` into a 2-column grid and stacks `.bottom` items vertically.

## File Structure
```text
ps4/
├── ps4.html                             # Footer HTML markup and embedded CSS
├── responsive-footer-desktop-output.png # Desktop view output screenshot
├── responsive-footer-mobile-output.png  # Mobile view output screenshot
└── README.md                            # Problem statement documentation
```

## How to Run
Open `ps4.html` directly in any web browser.

## Output

### Desktop View
![Responsive Footer Desktop Output](./responsive-footer-desktop-output.png)

### Mobile View
![Responsive Footer Mobile Output](./responsive-footer-mobile-output.png)
