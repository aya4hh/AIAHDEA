# Portfolio

My personal portfolio website, built with plain HTML, CSS and a little JavaScript. It shows my selected work, a short bio, my education and experience, and a waitlist for commissions (opening soon).

**Live site:** [aiahdea.vercel.app](https://aiahdea.vercel.app/)

## Features

- Responsive layout for phones, tablets, laptops and large monitors, with a mobile menu
- Light and dark mode with a toggle (remembers your choice and follows your device setting)
- Selected work grid with category filters (All, Design, Web)
- Project popup: click a card to see a larger image, plus optional description, tools and link
- About section with quick facts and tools
- "Journey so far" section with an education and experience timeline and hackathon cards
- "Commissions opening soon" waitlist form that sends to my email (falls back to opening the visitor's email app)
- Fade-in on scroll, active nav highlighting, and a back-to-top button
- Custom logo, favicon, and an easy-to-change colour theme

## Built with

- HTML5
- CSS3 (custom properties, Grid, Flexbox, media queries)
- JavaScript (theme toggle, menu, filter, popup, scroll effects, form handling)
- Google Fonts: Fraunces and DM Sans

## Project structure

```
.
├── index.html     # page content and JavaScript
├── style.css      # all styles, theme colours and responsive rules
├── logo.png       # logo (transparent background)
├── favicon.png    # browser tab icon
├── *.png / *.jpg  # project screenshots and profile photo
└── README.md
```

## Run it locally

No install or build step is needed.

1. Download or clone this repository.
2. Open `index.html` in your browser.

## Customize

- **Colours:** edit the variables at the top of `style.css`. Light theme is in `:root`, dark theme is in `[data-theme="dark"]` (`--accent`, `--paper`, `--ink`).
- **Work:** in `index.html`, edit each card's image, title and label. To fill the popup, add `data-desc="..."`, `data-tools="..."` and `data-link="..."` to the card.
- **Journey section:** replace the placeholder entries (the ones with `is-placeholder`) with real education, experience and hackathons, then delete `is-placeholder` from each.
- **Waitlist form:** create a free form at [Formspree](https://formspree.io/) and replace `your-form-id` in the form's `action` URL. Until then, the form opens the visitor's email app instead.
- **Contact details:** update the email and social links in the footer.
- **Opening commissions:** the Services, How it works and commission form sections are saved in a comment inside `index.html`, with steps for restoring them.

## Deploy

The site is static, so it can be hosted for free:

- **Vercel** (current): connect this repo, or drag and drop the folder.
- **GitHub Pages:** Settings → Pages → select the `main` branch → Save.
- **Netlify:** drag and drop the folder, or connect this repo.

## Contact

- Email: [aiahdea.works@gmail.com](mailto:aiahdea.works@gmail.com)
- Instagram: [@whozzaiah](https://www.instagram.com/whozzaiah)
- Facebook: [alliah.lalala](https://www.facebook.com/alliah.lalala/)
- GitHub: [aya4hh](https://github.com/aya4hh)

## License

© 2026. All rights reserved. The code structure may be used as a reference, but the logo, text and artwork are mine and may not be reused without permission.
