# Assets

Put optional GIFs and images for answer options in this folder (for example, `cafe.gif` or `playlist.png`).

From `index.html`, reference each file with a relative path in the `CONFIG.optionImages` map, using `"questionId:optionIndex"` as the key (indexes start at 0):

```js
optionImages: {
  "place:0": "assets/cine.gif",
  "playlist:2": "assets/musica.png"
}
```

You can also set `image: "assets/cafe.gif"` directly on an option in `CONFIG.questions` (including the custom "Otra opción" entry, if you want it to show an image). When no image is set or the file fails to load, the option displays its emoji card instead.

Keep files small (ideally under 1–2 MB per GIF) and always use relative paths so the app works offline and on GitHub Pages subpaths. No external image URLs are required.
