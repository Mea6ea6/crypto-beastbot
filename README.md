<div align="center">
  <img src="img/xicon.svg" width="88" alt="BeastBot icon">

# BeastBot

**A bilingual (EN/RU) landing-page layout mockup for a fictional NFT-purchase automation bot.**

[![Live demo](https://img.shields.io/badge/Live%20demo-open-111827?style=for-the-badge)](https://mea6ea6.github.io/crypto-beastbot/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Sass](https://img.shields.io/badge/SCSS-CC6699?style=flat&logo=sass&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![BEM](https://img.shields.io/badge/BEM-000000?style=flat)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

<img src="docs/screenshots/home-desktop.png" width="720" alt="BeastBot home page, desktop">
</div>

## About

BeastBot is a front-end layout practice project (Yandex Practicum course): a dark, animated marketing landing page for an imaginary bot that automates NFT purchases (Magic Eden, Binance, Discord). It exists to practice responsive layout, SCSS and scroll animations. There is no real product or backend behind it.

## Screenshots

| Desktop | Mobile |
| --- | --- |
| <img src="docs/screenshots/home-desktop.png" width="360" alt="Home page desktop"> | <img src="docs/screenshots/home-mobile.png" width="180" alt="Home page mobile"> |

## Features

- Two language versions: English (`index.html`) and Russian (`index-ru.html`) with a header switch between them
- Sections: hero, benefits, "How It Works", "Meet the dashboard", supported platforms, three demo pricing tiers ($99 / $199 / $499 per month), "Get started now!" call-to-action
- Scroll-triggered animations with [WOW.js](https://wowjs.uk/) and [animate.css](https://animate.style/)
- Gradient headline text and a bot dashboard preview image
- Styles written in SCSS (`scss/`) and compiled to `css/style.css`
- Responsive layout (rules in `scss/_responsive.scss`, also appended to `css/style.css`); no horizontal scroll from 1440 px down to 320 px
- BEM class naming

## Tech stack

- HTML5
- CSS3 / SCSS (Flexbox, Grid, BEM)
- JavaScript (WOW.js)
- animate.css (loaded from CDN)
- Git

## Project structure

```
crypto-beastbot/
├── css/            # compiled stylesheet
├── fonts/          # project fonts
├── img/            # logos, icons, screenshots (SVG/PNG), xicon.svg favicon
├── js/             # wow.min.js
├── scss/           # SCSS sources (style.scss, _media.scss, _responsive.scss)
├── index.html      # English page
└── index-ru.html   # Russian page
```

## Getting started

No build step is required for viewing — it is a static layout.

```bash
# open directly
open index.html

# or serve it locally
npx serve .
```

## Notes

- The "How It Works" section shows a static preview image (no video).
- Pricing tiers and the dashboard preview are placeholder demo content.
- `css/style.css` is edited directly; `scss/` holds the sources, and `scss/_media.scss` is the legacy media-query partial, not used by the shipped CSS.
- Educational layout mockup; not affiliated with the brand; names/logos belong to their owners.

## Related projects

Part of a series of crypto/NFT landing-page layout mockups built while practicing HTML, CSS, JS, Git, Flexbox, Grid and BEM:

- [crypto-doge](https://github.com/Mea6ea6/crypto-doge)
- [crypto-terium](https://github.com/Mea6ea6/crypto-terium)
- [crypto-solscan-1](https://github.com/Mea6ea6/crypto-solscan-1)
- [crypto-solscan-2](https://github.com/Mea6ea6/crypto-solscan-2)
- [crypto-simple-swap](https://github.com/Mea6ea6/crypto-simple-swap)
- [crypto-shib](https://github.com/Mea6ea6/crypto-shib)
- [crypto-serum](https://github.com/Mea6ea6/crypto-serum)
- [crypto-phantom](https://github.com/Mea6ea6/crypto-phantom)
- [crypto-magic-eden](https://github.com/Mea6ea6/crypto-magic-eden)
- [crypto-aptos](https://github.com/Mea6ea6/crypto-aptos)
</content>
