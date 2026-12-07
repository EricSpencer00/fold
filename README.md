# fold

fold searches for ways to chain rectangular tiles across a grid, so each tile hinges on a far corner of the one before it and swings into place without overlapping. It draws the result in 3D in the browser. One HTML file, no build step.

- **Tile size.** Set the tile's length and width in the panel; the chain is built from copies of that tile.
- **Two corner rules.** `any` lets each hinge pick either far corner and any direction, tightest fit first. `same` always uses one corner and turns right only, most turned first.
- **Clipping.** Turn clipping on to require the straight slide-out path to be empty too.
- **Reach cap.** Each step checks how many free cells the chain can still reach, so a tile that walls itself in is caught early.

## Run it

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## License

No license file yet.
