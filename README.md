# Rock-Paper-Scissors

A browser simulation in which 100 moving rock, paper, and scissors sprites compete until one type remains. Collisions convert the losing sprite according to the usual rules: rock beats scissors, scissors beats paper, and paper beats rock.

Built with JavaScript and Phaser 3.60.0, loaded from jsDelivr. No package installation or build step is required.

## Run locally

With Python 3 installed:

```sh
git clone https://github.com/Obsivium/Rock-Paper-Scissors.git
cd Rock-Paper-Scissors
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000>. Internet access is required to load Phaser from the CDN.

The simulation starts automatically at the browser's initial window size. When one type wins, click the canvas to restart. Reload after resizing the window to recalculate the canvas dimensions.

## Customize

The simulation lives in `main.js`. Change `Speed` to adjust movement, or edit the sprite initialization and update loops together to change the population. Artwork is loaded from the PNG files and `background.jpeg` in the repository root.

## Files

- `index.html` — page and Phaser dependency.
- `main.js` — movement, collision rules, and restart behavior.
- `rock.png`, `paper.png`, `scissors.png` — simulation sprites.

No license file is currently included.
