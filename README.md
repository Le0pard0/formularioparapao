# Cita Romántica

A single-file, self-contained romantic invitation web app for choosing a date together. It runs offline from `file://`, has no external dependencies, no fonts or scripts from CDNs, and no backend. All paths are relative, so it also works on GitHub Pages project sites hosted under a subpath.

## Files

- `index.html` — complete application (HTML, CSS, and JavaScript inline).
- `assets/` — optional folder for GIFs and images used by answer options.
- `assets/README.md` — short guide for adding media files.

## Personalize the invitation

Open `index.html` and edit the `CONFIG` object at the top of the `<script>` block:

```js
const CONFIG = {
  yourName: "Tu nombre",
  partnerName: "Mi persona favorita",
  introTitle: "Una cita, a tu manera",
  introText: "Hay muchas formas de pasar un rato juntos... {partnerName}.",
  closingNote: "Ya está todo listo, {partnerName}... {yourName}.",
  questions: [
    {
      id: "place",
      title: "¿A dónde te gustaría ir?",
      options: [
        { label: "Café con libros y torta", emoji: "🕯️" },
        // ...
      ]
    }
    // ...
  ],
  optionImages: {
    // "place:0": "assets/cafe.gif"
  }
};
```

- `{yourName}` and `{partnerName}` are placeholders you can use in `introTitle`, `introText`, and `closingNote`. They are replaced with the values of `yourName` and `partnerName` at render time.
- `questions` is an array of `{ id, title, options }`. Each option has `label`, `emoji`, and an optional `image` plus optional `alt` text. Keep one question per screen; the progress bar and shareable hash adapt to the number of questions and options automatically.
- To change the visible page title in the browser tab, edit `<title>` in `<head>`.

## Add GIFs or images

1. Copy your GIF, PNG, JPEG, or WebP files into `assets/` alongside `index.html`.
2. Add a relative path to `CONFIG.optionImages` using the `"questionId:optionIndex"` key (indexes start at 0):

```js
optionImages: {
  "place:0": "assets/cafe.gif",
  "when:3": "assets/sorpresa.png"
}
```

Alternatively, set `image` directly on an option:

```js
{ label: "Café con libros y torta", emoji: "🕯️", image: "assets/cafe.gif", alt: "Mesita de café con libros" }
```

Images are displayed in a rounded, cropped frame with `object-fit: cover` and `loading="lazy"`. Meaningful `alt` text defaults to the option label. If no image is configured or the file fails to load, the option falls back cleanly to its emoji card. All default options are image-free, so the app is complete without any assets.

Keep paths relative (`assets/example.gif`), never absolute or rooted (`/assets/example.gif`, `C:\...`, `https://...`), so the app works both offline and under a GitHub Pages subpath.

## Preview locally

- Double-click `index.html`, or open it directly in a browser (`file:///.../cita-romantica/index.html`). No server or build step is needed.
- Optional local server from the `cita-romantica` folder, if you prefer an HTTP origin for clipboard access:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Shareable state

Selections are serialized into the URL hash, for example `#cita=0-2-1-3-0` (one zero-based option index per question). Opening a link with a valid hash jumps straight to the celebration screen showing the chosen date. Invalid hashes fall back to the intro screen. The celebration screen also offers a "Compartir invitación" button that copies a formatted Spanish summary plus the current URL, with a manual-copy fallback, and a WhatsApp share link.

## Publish on GitHub Pages

On GitHub's free plan, GitHub Pages for user/organization sites requires a **public repository** (private repositories with Pages require a paid plan). The steps below use a public repository:

1. Create a folder on your computer containing `index.html` and `assets/` (this `cita-romantica` folder).
2. Create a new public repository on GitHub, for example `cita-romantica`.
3. Upload the contents of this folder to the repository root (or use `git init`, `git add .`, `git commit`, `git remote add origin <your-repo-url>`, `git push`).
4. In the repository, open **Settings** → **Pages**.
5. Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
6. Select branch `main` (or `master`) and folder `/ (root)`, then click **Save**.
7. Wait a minute for deployment. Your invitation will be available at `https://<username>.github.io/cita-romantica/` (or at `https://<username>.github.io/` if the repository is named `<username>.github.io`).
8. Test the live URL, including a shared `#cita=...` link and at least one configured GIF, before sending it to your partner.

Note: GitHub Pages is public on the free plan, so avoid personal information you would not want visible publicly, and remember that chosen answers appear in shared links.

## Asset size tips

- Keep GIFs small: aim for **under 1–2 MB each** (short loops, 400–600 px wide, reduced palette/frames). Use a GIF compressor or convert to an optimized WebP/APNG when possible.
- GitHub Pages has a soft **1 GB repository size** recommendation and a **100 MB per-file** limit; stay well below both.
- GIFs load only when their screen renders (`loading="lazy"`); with many large animations, initial rendering may feel slower on mobile data.
- Use relative paths everywhere so the same folder works offline and on any subpath.

## Accessibility

The app is mobile-first and keyboard-friendly: native radio groups for options, visible focus outlines, `aria-live` announcements on screen and step changes, semantic progress indicators, sufficient touch targets, and full `prefers-reduced-motion` support (animations and confetti are disabled when requested).
