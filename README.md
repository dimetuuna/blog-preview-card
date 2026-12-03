# Blog Preview Card

[![Live site](https://img.shields.io/badge/Live%20site-2ea44f?style=for-the-badge&logo=netlify&logoColor=white)](https://blogpreviewcard-dimetuuna.netlify.app/)
[![Code](https://img.shields.io/badge/Code-github-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/dimetuuna/blog-preview-card)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](./LICENSE)

A responsive blog preview card built for the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Semantic HTML, a design-token stylesheet and no JavaScript at all.

![Screenshot of the blog preview card](screenshots/card.webp)

## What it does

- A single article card with an illustration, a topic tag, a publication date, a title, an excerpt and the author.
- The title changes colour on hover, and the pointer reacts over the author block.
- The card keeps a 375px measure and centres itself on every screen size.

## Details

- **Semantic markup** — `<main>`, `<article>` and a list for the topics, so the card is announced correctly by screen readers.
- **Design tokens** — colours, widths, font sizes and weights live in `css/variables.css` as custom properties, following the challenge style guide.
- **Modern CSS** — CSS nesting and custom properties, with no framework and no preprocessor.
- **Self-hosted fonts** — the Figtree variable font files ship in `assets/fonts/`, with the Google Fonts stylesheet as the fallback.
- **Zero JavaScript** — there is no `<script>` tag on the page.

## Run it locally

There is no build step. Open the file in your browser:

```bash
git clone https://github.com/dimetuuna/blog-preview-card.git
cd blog-preview-card
```

Then open `index.html`.

## Project structure

```
index.html          the card
css/
├── variables.css   design tokens (colours, widths, typography)
└── app.css         layout and styles
assets/
├── fonts/          Figtree variable font files and their licence
└── images/         illustration and avatar
design/             the original challenge design files
style-guide.md      the challenge style guide
```

## Links

- Live site — https://blogpreviewcard-dimetuuna.netlify.app/
- Challenge — https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS
- Portfolio — https://dimetuuna.github.io/portfolio


## Related projects

More front-end work by [Pablo Bermejo](https://github.com/dimetuuna):

- [Portfolio](https://github.com/dimetuuna/portfolio) — the bilingual Next.js site that presents this and every other project.
- [Intro Section with Dropdown Navigation](https://github.com/dimetuuna/intro-section-dropdown-navigation) — a dropdown navigation that collapses into an accessible mobile menu.
- [Interactive Card Details Form](https://github.com/dimetuuna/interactive-card-details-form) — a card form with live preview and per-field validation.


## Author

Built by [Pablo Bermejo](https://github.com/dimetuuna).
