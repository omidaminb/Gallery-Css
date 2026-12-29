# Gallery

A responsive news and magazine-style gallery website built with HTML and CSS. The project displays articles, featured images, category sections, and media content in a clean editorial layout.

Live demo: https://gallery-self-iota.vercel.app/

## Features

- Responsive navigation menu with dropdown items
- Featured article grid
- Business, Culture, Politics, and Travel sections
- Responsive content sliders and article cards
- Footer with social links and a newsletter form
- Mobile and tablet layouts using CSS media queries
- CSS Grid and Flexbox layouts
- SVG icons and locally stored images

## Project Structure

```text
Gallery/
├── img/
│   ├── img_1_horizontal.jpg
│   ├── img_1_sq.jpg
│   ├── img_1_vertical.jpg
│   └── ...
├── index.html
├── style.css
├── media.css
└── README.md
```

- `index.html` — Main page structure and content
- `style.css` — Global styles, CSS variables, typography, components, and desktop layout
- `media.css` — Responsive styles for tablets and mobile devices
- `img/` — Images used throughout the website

## Technologies

- HTML5
- CSS3
- CSS Custom Properties
- CSS Grid
- Flexbox
- Media Queries
- SVG

## Getting Started

This project requires no package installation or build process.

### Clone the repository

```bash
git clone https://github.com/omidaminb/Gallery.git
cd Gallery
```

### Run locally

Open `index.html` directly in a browser, or start a local HTTP server:

```bash
python3 -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## Responsive Behavior

The layout adapts to multiple screen sizes through `media.css`:

- Desktop: multi-column article and gallery grids
- Tablet: reduced column counts and adjusted spacing
- Mobile: stacked sections and single-column layouts
