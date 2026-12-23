# Personal Portfolio

A responsive multi-page personal portfolio website built with HTML, CSS and JavaScript, with GSAP scroll animations.

**Live site:** [https://tinapaaay.github.io/Personal-Portfolio/](https://tinapaaay.github.io/Personal-Portfolio/)

This project is part of the [Personal Portfolio project on roadmap.sh](https://roadmap.sh/projects/portfolio-website). I converted my previous HTML-only website into a personal portfolio and used CSS to improve its layout, styling, and responsiveness.

## Pages

- Home
- About
- Projects (with eight case studies)
- Articles
- Contact
- Résumé

## Features

- Plum editorial design: cream paper, one deep plum accent, Plus Jakarta Sans headlines and a Bodoni Moda wordmark. The full system is in [DESIGN.md](DESIGN.md) (Google's DESIGN.md format; check it with `npx -y @google/design.md@0.4.0 lint DESIGN.md`)
- Live project previews: each project runs inside a browser-style window (GitHub Pages), with a desktop / mobile toggle and click-to-try
- Pinned horizontal scroller of live projects on the home page
- Scroll animations with GSAP (ScrollTrigger + SplitText): letter-by-letter hero, the name spreading as you scroll, masked headline reveals, words lighting up as you read, and a plum circle that floods the screen
- Native scrolling and click-to-load live previews, so the page stays smooth; fade-in reveals still work if the animation libraries don't load
- Case studies for TrailPeak, Kongbu, Raven, Leemo Cocktails, BugSpace, CS Expo, Little Feelings and CSS Casebook, and articles on building the live previews and fixing text contrast
- Contact form that sends real messages through FormSubmit, with an email fallback
- Printable résumé page and one-page PDF download
- Branded document template ([document-template.html](document-template.html)) for papers and reports: copy it, fill it in, and print to PDF in the same plum editorial style (see "Document" in [DESIGN.md](DESIGN.md))
- Share image and Open Graph tags for link previews, a sitemap and a custom 404 page
- Live previews load only on tap on phones and with data saver on
- Full-screen plum mobile menu and responsive layout for desktop and mobile

## Built With

- HTML5
- CSS3
- Vanilla JavaScript
- GSAP, ScrollTrigger, and SplitText (from CDN)
- Git and GitHub

## What I Practiced

- Using Flexbox for layouts and navigation
- Creating responsive designs with media queries
- Styling forms, cards, links, and buttons
- Using CSS variables for reusable colors
- Organizing a multi-page website
- Publishing a project using GitHub

## Project Reference

[Personal Portfolio – roadmap.sh](https://roadmap.sh/projects/portfolio-website)

## Author

Christine Joy Espiritu

- GitHub: [@tinapaaay](https://github.com/tinapaaay)

## Development guide

See [Development and maintenance](docs/DEVELOPMENT.md) for setup, source files, implementation limits, editing instructions, verification, and deployment.

The latest accessibility check (routes, tools, fixes and what is not covered yet) is in [docs/accessibility-audit.md](docs/accessibility-audit.md).

## Run locally

From the repository root, run `python3 -m http.server 5500`, then open [localhost:5500](http://localhost:5500). Python 3 is only a development-server option; VS Code Live Server also works. Stop the server with Ctrl+C. No package installation or build is required to serve this checkout.
