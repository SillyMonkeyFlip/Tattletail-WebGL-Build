# Tattletail: finished WebGL build

This repo holds only the playable browser build. The Unity projects are in the `Tattletail-2022` repo.

Double-clicking `index.html` won't work. Install Python, open a terminal in this folder and run:

```
python -m http.server 8000 --bind 127.0.0.1
```

Then open http://localhost:8000 in Chrome. The game fills the window, and there is a Full screen button in the corner.
