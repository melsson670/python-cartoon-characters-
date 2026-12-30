# Pikachu Turtle Drawing 🎨

A Python project that uses the built-in `turtle` graphics library to draw a cute Pikachu character — complete with ears, eyes, cheeks, mouth, body, tail, and a red cap.

---

## 👤 Author

**Li An Ming**

---

## 📖 About the Project

This project is a creative Python script that leverages `turtle` — Python's standard graphics library — to procedurally draw Pikachu step by step. Every part of the character (ears, eyes, mouth, cheeks, body, tail, cap, etc.) is drawn using turtle movements, circles, and fills.

The project is a fun demonstration of:
- Object-oriented programming in Python (`Pikachu` class)
- Procedural drawing with `turtle` commands
- Creative use of geometry (circles, arcs, angles) to render a recognizable character

---

## ✨ Features

- 🐹 Draws a full Pikachu character from scratch
- 👀 Detailed eyes with pupils and highlights
- 😊 Expressive mouth with tongue and nose
- 🔴 Red cheeks drawn with smooth arcs
- 🖤 Black-tipped ears
- 🟡 Body, arms, feet, and lightning-shaped tail
- 🧢 Red cap with a green leaf detail
- 🖱️ Drag support — you can drag the turtle and it will print its coordinates (useful for debugging/positioning)

---

## 🚀 Getting Started

### Prerequisites

- Python 3.x (no external packages required — `turtle` is built into Python's standard library)

### Running the Project

```bash
# Clone the repository
git clone https://github.com/your-username/pikachu-turtle.git

# Navigate into the project folder
cd pikachu-turtle

# Run the script
python hlo5.py
```

A turtle graphics window titled **"Pikachu"** will open and the drawing will begin automatically.

---

## 🗂️ Project Structure

```
pikachu-turtle/
│
├── hlo5.py        # Main script — draws Pikachu
└── README.md      # Project documentation
```

---

## 🧠 How It Works

The script defines a `Pikachu` class that encapsulates a `turtle.Turtle()` object. Each part of Pikachu is drawn by a dedicated method:

| Method | Description |
|---|---|
| `body()` | Draws the main body, ears, arms, feet, and tail |
| `left_eye()` / `right_eye()` | Draws the eyes with pupils and white highlights |
| `mouth()` | Draws the mouth, tongue, and nose |
| `left_cheek()` / `right_cheek()` | Draws the red cheeks |
| `color_left_ear()` / `color_right_ear()` | Colors the black ear tips |
| `cap()` | Draws the red cap with a green leaf |
| `no_trace_goto(x, y)` | Moves the turtle without drawing a line |

The `start()` method calls `body()`, which orchestrates the drawing of all components.

---

## 🛠️ Customization

Want to tweak Pikachu? Here are some easy places to start:

- **Change colors** — Modify the `fillcolor(...)` calls (e.g., `#F6D02F` for the yellow body)
- **Adjust drawing speed** — Change `t.speed(9)` in `__init__` (1–10, or 0 for fastest)
- **Resize the canvas** — Modify `turtle.screensize(800, 600)` in `main()`
- **Move elements** — Use the drag feature to find coordinates, then adjust the `no_trace_goto(x, y)` calls

---

## 📝 Notes

- The drag callback (`get_position`) prints the turtle's coordinates to the console — handy for fine-tuning element positions.
- `turtle.tracer(False/True)` is used around cheek drawing to speed up rendering.
- The turtle is hidden at the end (`t.hideturtle()`) for a clean final image.

---

## 📄 License

This project is open source and available for educational and personal use. Feel free to fork, modify, and share!

---

## 🙏 Acknowledgments

- Inspired by the classic Pikachu character from Pokémon
- Built with Python's built-in `turtle` module

---

**Made with ❤️ by Li An Ming**
