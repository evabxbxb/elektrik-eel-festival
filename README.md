# Elektrik Eel Festival – Responsive Event Website

A three-page website for a fictional electronic music festival touring Brisbane, Sydney and Melbourne. Built with HTML, CSS and JavaScript (jQuery), with a neon underwater theme, an image carousel and a mobile-friendly layout.

**Live site:** [[View it on GitHub Pages](LIVE_LINK_HERE)](https://evabxbxb.github.io/elektrik-eel-festival/)

![Home page](screenshots/home.jpg)

## Pages

- **Home** – hero banner with interactive colour-changing title, live countdown, tour dates, ticket prices, headliner carousel, subgenres, embedded setlist (Spotify and YouTube) and merchandise
- **Lineup** – grid of artist cards with alternating pink and teal panels
- **Locations** – the three venues with embedded Google Maps

| Lineup page | Mobile view |
|---|---|
| ![Lineup page](screenshots/lineup.jpg) | ![Mobile view](screenshots/mobile.jpg) |

## Features

- Responsive layout using Flexbox, with a hamburger menu on small screens
- Hero title that changes colour as the mouse moves (jQuery `mousemove`)
- Live countdown timer that switches to "ITS ON" once the date passes (JavaScript `setInterval`)
- Auto-playing headliner carousel with arrows and dot navigation (Skippr jQuery plugin)
- Embedded Spotify playlist, YouTube video and Google Maps
- Self-hosted web fonts with `@font-face`

## Tech

HTML5 · CSS3 (Flexbox, media queries, custom fonts) · JavaScript · jQuery

## Run it locally

No build step. Download or clone the repo and open `index.html` in your browser.

## Credits

- The festival, lineup and artists are **fictional**. Artist and headliner images are original generated artwork, and the merchandise mock-ups were designed for this project.
- Fonts: [Orbitron](https://github.com/theleagueof/orbitron) and [Monoton](https://fonts.google.com/specimen/Monoton), both under the SIL Open Font License (see `fonts/`).
- [jQuery](https://jquery.com/) (MIT licence) and the Skippr carousel plugin.
- Hero, background, location and logo images: Unsplash, Google, Pinterest

Originally built for DIG103A at Torrens University Australia (2024) and updated for this portfolio.
