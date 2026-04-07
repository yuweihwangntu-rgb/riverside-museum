# 🏛️ The Riverside Museum Project

**An interactive, story-driven geotechnical engineering exercise**

A web-based educational game covering **Chapter 9 (In Situ Stresses)** and **Chapter 10 (Stresses in a Soil Mass)** from *Principles of Geotechnical Engineering* (Das/Sobhan, 9th Ed.).

## 🎮 [Play the Game →](https://YOUR_USERNAME.github.io/riverside-museum/)

> Replace `YOUR_USERNAME` with your GitHub username after deploying.

## About

Students play as a junior geotechnical engineer tasked with designing the foundation for a new museum on the banks of the Tamsui River. Through 7 connected missions, they work through real engineering challenges:

| # | Mission | Topic | Chapter |
|---|---------|-------|---------|
| 1 | 🔍 Know Your Site | Effective stress calculation | Ch 9 |
| 2 | ⬆️ Excavation Crisis | Upward seepage effects | Ch 9 |
| 3 | ⚠️ Boiling Alert | Critical hydraulic gradient | Ch 9 |
| 4 | 🏗️ Sheet Pile Defense | Heaving safety check | Ch 9 |
| 5 | ⭕ Foundation Design | Mohr's circle analysis | Ch 10 |
| 6 | 🏛️ Load Transfer | Boussinesq point load | Ch 10 |
| 7 | 🏁 Mission Complete | Rectangular foundation stress | Ch 10 |

## Features

- **Story-driven**: Three characters (boss, senior engineer, you) guide the narrative
- **Step-by-step**: Each mission breaks complex problems into guided calculation steps
- **±5% tolerance**: Answers accepted within 5% of exact value
- **Hints on demand**: Progressive hints after incorrect attempts
- **Design lessons**: Each mission ends with a real engineering design concept
- **Sequential unlock**: Missions unlock one by one, building on previous results
- **No install needed**: Runs entirely in the browser

## For Instructors

This game is designed as an **in-class team exercise** (~50–70 minutes). Companion documents:

- **Student handout** (`.docx`) — printable worksheet with calculation tables
- **Answer key** (`.docx`) — full solutions with detailed work and discussion guides

Contact the author for these materials.

## Deployment

This is a single-file web app (`index.html`). No build step required.

### GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set Source to **Deploy from a branch** → `main` / `/ (root)`
4. Your game will be live at `https://YOUR_USERNAME.github.io/riverside-museum/`

### Local

Just open `index.html` in any modern browser.

## Tech Stack

- React 18 (CDN)
- Babel Standalone (in-browser JSX transpilation)
- HTML5 Canvas (soil profile & Mohr's circle diagrams)
- Zero dependencies, zero build step

## License

This educational material is provided for academic use. The underlying textbook content is based on *Principles of Geotechnical Engineering, SI, 9th Edition* by Braja M. Das and Khaled Sobhan (Cengage Learning, 2018).
