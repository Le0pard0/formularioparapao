# Cita Romántica

A single-file, self-contained romantic invitation web app for choosing a date together. It runs offline from `file://`, has no external dependencies, no fonts or scripts from CDNs, and no backend. All paths are relative, so it also works on GitHub Pages project sites hosted under a subpath.

## Files

- `index.html` — complete application (HTML, CSS, and JavaScript inline).
- `assets/` — optional folder for GIFs and images used by answer options.
- `assets/README.md` — short guide for adding media files.

## Features

- Progressive 5-question flow with a progress indicator, summary screen, and celebration screen.
- Sky-blue romantic visual theme with inline cat-themed SVG/CSS details (no external images required).
- Optional image/GIF support for answer options, with automatic emoji fallback when an image is missing.
- Custom free-text option on the "place" question ("Otra opción"). The typed text is shown in the summary, celebration, share text, WhatsApp message, and shareable URL.
- Shareable state encoded in the URL hash.
- Primary celebration CTA that opens WhatsApp with a prefilled summary to a configured number.
- Secondary "copy invitation" action with manual-copy fallback.
- Mobile-first responsive layout, keyboard-friendly controls, visible focus styles, `aria-live` announcements, and `prefers-reduced-motion` support.

## Personalize the invitation

Open `index.html` and edit the `CONFIG` object at the top of the `<script>` block:

```js
const CONFIG = {
  yourName: "Tu nombre",
  partnerName: "Mi persona favorita",
  whatsappNumber: "526691162728",
  introTitle: "Una cita, a tu manera",
  introText: "Hay muchas formas de pasar un rato juntos... {partnerName}.",
  closingNote: "Ya está todo listo, {partnerName}... {yourName}.",
  questions: [
    {
      id: "place",
      title: "¿A dónde te gustaría ir?",
      options: [
        { label: "Cine", emoji: "🎬" },
        { label: "Cabanna", emoji: "🌴" },
        { label: "Italiana", emoji: "🍝" },
        { label: "Cortes", emoji: "🥩" },
        { label: "Sushi", emoji: "🍣" },
        { label: "Otra opción", emoji: "✍️", custom: true }
      ]
    }
    // ...
  ],
  optionImages: {
    // "place:0": "assets/cafe.gif"
  }
};
```

- `{yourName}` and `{partnerName}` are placeholders you can use in `introTitle`, `introText`, and `closingNote`. They are replaced with the configured values at render time.
- `whatsappNumber` is the destination number used by the celebration WhatsApp button (international format, digits only).
- `questions` is an array of `{ id, title, options }`. Each option has `label`, `emoji`, optional `image`, optional `alt`, and optional `custom: true`.
- A `custom: true` option reveals a labeled text input (`maxlength="120"`). The "Next" button stays disabled until the input contains non-whitespace text. The custom text is stored in app state and included in the summary, share text, WhatsApp message, and URL hash.
- To change the visible browser tab title, edit `<title>` in `<head>`.

## Add GIFs or images

1. Copy your GIF, PNG, JPEG, or WebP files into `assets/` alongside `index.html`.
2. Add a relative path to `CONFIG.optionImages` using the `"questionId:optionIndex"` key (indexes start at 0):

```js
optionImages: {
  "place:0": "assets/cine.gif",
  "when:3": "assets/sorpresa.png"
}
```

Alternatively, set `image` directly on an option:

```js
{ label: "Cine", emoji: "🎬", image: "assets/cine.gif", alt: "Cinema seats" }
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

Selections are serialized into the URL hash, for example `#cita=0-2-1-3-0` (one zero-based option index per question). When the custom "Otra opción" is selected for the place question, the hash also includes the typed text as a URL-encoded note, for example:

```text
#cita=5-0-1-3-0&nota=Un%20paseo%20por%20la%20playa
```

On load and on `hashchange`, the app parses and validates the hash:

- The answer count must match the configured question count.
- Each answer index must be within the valid range for its question.
- The custom note is only accepted when the custom option is selected.
- The custom note is trimmed, normalized, and limited to 120 characters.

Invalid hashes are ignored and the app falls back to the intro screen.

## WhatsApp and sharing

On the celebration screen:

- **Primary CTA:** "Enviar resultados por WhatsApp 💌" opens `https://wa.me/<whatsappNumber>?text=...` in a new tab with the full Spanish summary. The message includes every selected answer (including custom text when used), the closing signature, and the shareable URL with the current hash.
- **Secondary action:** "Compartir invitación" copies the same formatted summary to the clipboard.
- If automatic clipboard access is not available, a manual-copy text box is shown as a fallback.

## Publish on GitHub Pages

On GitHub's free plan, GitHub Pages for user/organization sites requires a **public repository** (private repositories with Pages require a paid plan). The steps below use a public repository:

1. Create a folder on your computer containing `index.html` and `assets/` (this `cita-romantica` folder).
2. Create a new public repository on GitHub, for example `cita-romantica`.
3. Upload the contents of this folder to the repository root (or use `git init`, `git add .`, `git commit`, `git remote add origin <your-repo-url>`, `git push`).
4. In the repository, open **Settings** → **Pages**.
5. Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
6. Select branch `main` (or `master`) and folder `/ (root)`, then click **Save**.
7. Wait a minute for deployment. Your invitation will be available at `https://<username>.github.io/cita-romantica/` (or at `https://<username>.github.io/` if the repository is named `<username>.github.io`).
8. Test the live URL, including a shared `#cita=...` link, a custom-option link with `&nota=...`, the WhatsApp button, and at least one configured GIF, before sending it to your partner.

Note: GitHub Pages is public on the free plan, so avoid personal information you would not want visible publicly, and remember that chosen answers appear in shared links.

## Asset size tips

- Keep GIFs small: aim for **under 1–2 MB each** (short loops, 400–600 px wide, reduced palette/frames). Use a GIF compressor or convert to an optimized WebP/APNG when possible.
- GitHub Pages has a soft **1 GB repository size** recommendation and a **100 MB per-file** limit; stay well below both.
- GIFs load only when their screen renders (`loading="lazy"`); with many large animations, initial rendering may feel slower on mobile data.
- Use relative paths everywhere so the same folder works offline and on any subpath.

## Accessibility

The app is mobile-first and keyboard-friendly: native radio groups for options, a labeled text input for the custom option, visible focus outlines, `aria-live` announcements on screen and step changes, semantic progress indicators, sufficient touch targets, and full `prefers-reduced-motion` support (animations and confetti are disabled when requested).
