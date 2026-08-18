# 🧠 3D Memory Game — Flask + Three.js + Bootstrap

A browser-based memory matching game built with **Flask** (backend), **Three.js** (3D card rendering), and **Bootstrap 5** (UI styling). Cards are rendered as 3D box meshes that flip in real time, with shapes drawn dynamically onto canvas textures — no external image assets required.

---

## ✨ Features

- 🎴 4×4 grid of animated 3D flip cards rendered with Three.js
- 🎨 8 unique shape/color pairs generated procedurally via HTML canvas textures
- 🖱️ Click-to-flip interaction using raycasting
- 🔢 Live move counter and match counter
- 🏆 Win detection with a completion message
- 🔄 One-click game reset/reshuffle
- 📱 Responsive Bootstrap-based layout (no custom CSS)

---

## 🛠️ Tech Stack

| Layer      | Technology                     |
|------------|---------------------------------|
| Backend    | Flask (Python)                  |
| 3D Engine  | Three.js (r128, via CDN)        |
| Styling    | Bootstrap 5.3.3 (via CDN)       |
| Game Logic | Vanilla JavaScript (inline)     |

---

## 📁 Project Structure

```
session2/
├── app.py                  # Flask application entry point
└── templates/
    └── index.html          # Game UI + Three.js game logic
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.7+
- pip

### Installation

1. Clone or download this project.
2. Navigate to the project folder:
   ```bash
   cd session2
   ```
3. Install Flask:
   ```bash
   pip install flask
   ```

### Running the App

```bash
python app.py
```

Then open your browser and visit:

```
http://127.0.0.1:5000/
```

---

## 🎮 How to Play

1. The board starts with all 16 cards face-down (showing `?`).
2. Click a card to flip it and reveal its shape/color.
3. Click a second card to try to find its match.
4. If the two cards match, they stay face-up and your match count increases.
5. If they don't match, they flip back after a short delay.
6. Match all 8 pairs in as few moves as possible to win!
7. Click **Reset Game** at any time to reshuffle and start over.

---

## ⚙️ How It Works

- **Cards** are `THREE.BoxGeometry` meshes with 6 materials — the front and back faces use `CanvasTexture` images drawn at runtime (shapes like circle, star, heart, hexagon, etc.), while the side faces are solid dark panels.
- **Flipping** is animated by interpolating each card's Y-axis rotation over a short duration using `requestAnimationFrame`.
- **Click detection** uses a `THREE.Raycaster` to determine which card mesh was clicked.
- **Game state** (flipped cards, matches, moves, win condition) is tracked entirely in-browser via JavaScript — no server-side game logic or database is used.
- **Styling** is handled exclusively through Bootstrap utility classes and components (navbar, cards, badges, alerts, buttons) — there is no custom `<style>` block.

---

## 🧩 Customization Ideas

- Add a timer or difficulty levels (e.g. 6×6 grid)
- Add sound effects on flip/match
- Persist high scores using Flask + a database
- Add card textures for images instead of drawn shapes
- Add multiplayer turn-based mode

---

## 📄 License

This project is provided as-is for educational and demo purposes. Feel free to modify and reuse it.
