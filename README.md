# Boro Dadu — Life, Poetry & Philosophy

An interactive family guide to the life, poetry, and philosophy of Sri Pramodchandra Goswamee (Boro Dadu, 1900–1985), based on *Gour Lila Aswadan* (compiled by Gauri Goswamee).

The site is a single static page for GitHub Pages. It has no build step.

**Live site:** https://bubulg1.github.io/borodadu/ (once GitHub Pages is enabled)

## Project structure

```
.
├── index.html   # The whole site: HTML, CSS (Tailwind via CDN), and JavaScript
├── assets/      # Images used on the page
│   ├── boro-dadu-portrait.jpg
│   ├── madanmohan-college.jpg
│   └── family.jpeg
├── README.md
└── CONTRIBUTING.md
```

## Running locally

No install is needed. You can open `index.html` directly in a browser, or serve the folder with a local web server so it behaves like GitHub Pages:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

Tailwind CSS and Google Fonts load from a CDN, so you need an internet connection.

## Adding or changing images

1. Put the image in `assets/`.
2. Set its path in the `ARCHIVE_IMAGES` object near the top of the script in `index.html`, for example `family: 'assets/family.jpeg'`.

If a path is empty, the page shows a placeholder card instead.

## Chapter links

Each life chapter can be opened directly with a URL hash, such as `#chapter-4`:

```
https://bubulg1.github.io/borodadu/#chapter-4
```

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the steps.
