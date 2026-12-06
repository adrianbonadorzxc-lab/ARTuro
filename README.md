# ARTuro: Design with Art, Code with Heart

Buksan ang `index.html` sa browser (kailangan ng internet para sa Tailwind CDN at Google Fonts).

```
ARTuro-site/
├── index.html                  ← HTML structure lang (may section comments)
├── css/
│   ├── 01-base.css             ← colors, reveal animations, nav, preloader, lightbox
│   ├── 02-icons.css            ← maliliit na icon masks
│   ├── 03-components.css       ← founder flip cards, logo process, elements, doodles
│   ├── 04-responsive-fixes.css ← phone-safe fixes, always-light theme
│   ├── 05-card-grid.css        ← slide/grid view ng cards
│   ├── 06-texture-marquee.css  ← mustard texture + marquee bar
│   └── 07-hero-nav.css         ← hero laptop, nav font, noscript fallback
├── js/
│   ├── tailwind-config.js
│   ├── data/                   ← dito mag-edit ng content
│   │   ├── founders.js         ← birthdays + Instagram ng founders
│   │   ├── site-data.js        ← palettes, fonts, products, assets
│   │   ├── product-images.js   ← image paths ng product cards
│   │   └── zodiac-images.js    ← zodiac medallions
│   ├── main.js                 ← core: reveal, scroll, lightbox, carousel, founders
│   ├── parallax-doodles.js
│   ├── selection-frames.js
│   ├── scroll-path.js          ← drawn path from hero to footer
│   ├── mobile-fixes.js
│   └── cards-extras.js         ← grid toggle + card lightbox
└── assets/images/
    ├── hero/  logo/ (process/, diagram-icons/)  founders/
    ├── mockups/  brand-post/  poster/  products/  zodiac/
```

Mahalaga: huwag baguhin ang pagkakasunod ng `<script>` tags sa dulo ng `index.html`.
