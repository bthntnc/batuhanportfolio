# Batuhan Tunca, product designer portfolio

Live: https://bthntnc.github.io/batuhanportfolio/

My portfolio site, designed and built with AI-assisted coding.

## How it was made
- **Design:** I set the visual direction in an AI design tool: a dark theme,
  a lime (#DDFF3D) and electric blue (#3D52FF) accent, Instrument Serif and Geist type.
- **Build:** I turned the design into working code by prompting an AI coding agent.
  I made the design decisions and reviewed each iteration. The AI wrote the code.

## What's inside
- WebGL shader background in the hero that follows the pointer, plus a cursor trail of project screens
- Project images drawn on a single WebGL canvas (Three.js) that bend with scroll speed (Lenis smooth scroll)
- Masonry project grid with case studies that open in place
- A live prototype of my app WORTH IT?: a slider that turns a price into the working hours it costs
- Copy-to-clipboard email buttons with a small confirmation animation
- Heavy effects switch off on touch devices and with reduced motion, and plain images show instead

## Structure
The site is `index.html` with libraries and the first projects' images embedded;
images for newer projects live in `img/`.
`og.jpg` is the link preview image. No build step; served with GitHub Pages from `main`.
