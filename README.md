# Irvan Maulana — Photography

Personal photography gallery. Single-file HTML, no framework, no build step.
Just open `index.html` in a browser, or host it as a static site.

## Stack

- Plain HTML + CSS + JS
- Google Fonts: **Playfair Display** (serif headings), **Inter** (sans body), **JetBrains Mono** (EXIF)
- Cloudinary for image hosting & on-the-fly resizing

## Edit photos later

All gallery data lives in the `SERIES` array inside the `<script>` block.

To swap to your own Cloudinary cloud:

```js
const CLOUD = 'demo';   // ← change to your cloud name
```

Each photo only needs:

```js
{
  id: 'samples/landscapes/nature-mountains',  // Cloudinary public_id
  ratio: '3:2',                               // 3:2 | 2:3 | 4:5 | 5:4 | 1:1 | 16:9 | 9:16
  title: 'Tugu, before sunrise',
  time:  '05:42',
  camera: 'fuji',                             // key into CAMERAS object
  focal: '35mm', aperture: 'f/2.0', shutter: '1/250s', iso: '400',
  date:  '2024.03.14'
}
```

URLs (thumb + full) and dimensions are generated automatically from `id` + `ratio`.

## Features

- Home: hero with auto-counted stats + 2-col series grid
- Series view: nested (no page reload), URL hash deep-link, masonry that respects each photo's aspect ratio
- Lightbox: modal card on desktop with dimmed backdrop, full-screen on mobile, keyboard ← → Esc, prev/next + counter
- Performance: `DocumentFragment` DOM building, `IntersectionObserver` scroll reveal, `loading="lazy"`, `width`/`height` attrs to prevent CLS, `<link rel="preconnect">` for fonts + Cloudinary

## License

© Irvan Maulana — All photographs.
