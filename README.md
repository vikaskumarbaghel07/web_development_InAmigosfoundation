# InAmigos Foundation — Website

A 5-page responsive awareness website for InAmigos Foundation, built with plain HTML, CSS and JavaScript (no build tools, no frameworks).

## Folder structure

```
ngo-website/
├── index.html          Home page
├── about.html           About / mission / founder / timeline
├── projects.html         All 6 projects in detail
├── gallery.html          Filterable photo gallery + lightbox
├── contact.html          Contact info, embedded map, contact form
├── css/
│   └── style.css        All shared styling
├── js/
│   └── script.js        Nav toggle, scroll reveal, counters, gallery filter/lightbox
└── README.md
```

## How to run it in VS Code

1. Unzip / copy this whole `ngo-website` folder into your project directory and open it in VS Code.
2. Install the **Live Server** extension (by Ritwick Dey) if you don't have it.
3. Right-click `index.html` → **Open with Live Server**.
4. The site will open in your browser at `http://127.0.0.1:5500` (or similar) and reloads automatically as you edit.

You can also just double-click `index.html` to open it directly in a browser — everything works without a server, except the smooth-scroll anchors on other future sub-pages.

## Notes

- Fonts (Fraunces + Work Sans) load from Google Fonts via CDN — an internet connection is needed the first time.
- Images are pulled live from the official InAmigos Foundation site. Replace the `<img src="...">` URLs in each HTML file with local files in an `assets/` folder if you'd like the site to work fully offline.
- The contact form on `contact.html` has no backend — it just shows a "Message Sent" confirmation. Hook it up to a service like Formspree, Netlify Forms, or your own backend to make it functional.
- All animations respect `prefers-reduced-motion`.
