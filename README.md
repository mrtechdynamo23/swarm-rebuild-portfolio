# Sudharrshan S — Portfolio

SOC Analyst (L1 & L2) · Microsoft Security Operations · SAP & Full-Stack Engineer · AI/ML

A scroll-built portfolio: three agent cursors (SOC·01, SAP·02, AI·03) draw each section live as you scroll, using GSAP + ScrollTrigger. Same agent-swarm technique as cursor-swarm.js (MIT).

## Run it
Plain static site, no build step. Open `index.html`, or deploy the folder as-is to GitHub Pages, Vercel or Netlify.

## Resume download
The **Resume** button (top right, plus the hero, contact and footer links) downloads `assets/Sudharrshan_S_Resume.pdf`.
To update it, replace that file and keep the same name.

## Your photos
The page already looks for these files. Until you add them, it shows the built-in artwork instead.

| File | Where it shows | Shape |
| --- | --- | --- |
| `assets/profile.jpg` | Hero, behind your name (shown greyscale) | Portrait, 4:5, at least 1000×1250 |
| `assets/about.jpg` | About section | Landscape, 16:10, at least 1600×1000 |

To add photos to **The lab** gallery, put them in `assets/` and add a line to the `LIFE` list in `script.js`:
`["my-photo.jpg", "Title", "Caption", "4/5"]`

## Files
- `index.html` — all sections and text
- `styles.css` — theme (colours are in `:root` at the top)
- `script.js` — skills slides, projects, ticker, gallery and the agent animation
- `assets/` — artwork, favicon and resume PDF
