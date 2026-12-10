# Can Do Project: coming-soon page

The coming-soon page for [Can Do Project](https://www.candoproject.co), a creative wellness brand that makes hands-on products to help people step away from screens. It holds the domain while the Shopify store is built: it previews the first products and collects early-access signups. It is a single static page in plain HTML, CSS and JavaScript, with no build step.

## Features

- **Hero:** kinetic "play to pause" headline and brand coins you can drag and throw. Tapping a coin without dragging swaps its shape.
- **Product preview:** a deck of product cards with names, descriptions, kit contents and festive prices. On desktop the deck is pinned and dealt out as you scroll. On phones it becomes a swipe carousel.
- **Manifesto:** a "why we exist" section that reads word by word as you scroll.
- **Early-access signup:** an email form with client-side validation and a success state. It posts to the URL in the form's `data-endpoint` attribute (see [Signup form](#signup-form)).
- **Instagram:** links and a QR code for `@can.do_project`.
- **Accessibility:** skip link to the signup form, labelled controls, and scroll animations that switch off when the visitor prefers reduced motion. The draggable coins stay, because they only move when the visitor drags them.
- **Sharing:** page description, Open Graph and Twitter card metadata.
- `v1-playground/` only redirects the old preview address to the site root.

## Tech stack

- HTML, CSS and vanilla JavaScript, with no framework or bundler
- [GSAP](https://gsap.com) 3.13, vendored in `assets/vendor/gsap/`. The page loads core, ScrollTrigger, SplitText, Draggable and InertiaPlugin.
- Self-hosted variable fonts: Alan Sans and Nunito Sans (both OFL)
- WebP product images and an SVG icon sprite
- GitHub Pages hosting

## Project structure

```text
index.html            The page: header, hero, product deck, manifesto, signup, footer
style.css             Page layout, components and responsive rules
main.js               Signup form handling and all motion (coins, deck, ribbons, read-through)
assets/css/base.css   Shared brand tokens (colours, type) and @font-face rules
assets/icons.svg      Brand shapes, lockup and icon sprite
assets/img/           Product photos (WebP)
assets/fonts/         Alan Sans and Nunito Sans variable fonts
assets/vendor/gsap/   GSAP 3.13 and plugins
v1-playground/        Redirect from the old preview address to the root
CNAME                 Custom domain for GitHub Pages
.nojekyll             Serve files as-is (no Jekyll processing)
```

## Getting started

Prerequisites: any static file server. Python 3 is enough.

```sh
git clone https://github.com/sudo-poc/candoproject-coming-soon.git
cd candoproject-coming-soon
python3 -m http.server 8765
```

Open http://127.0.0.1:8765/. There is nothing to install or build. Edit the files and reload.

## Signup form

The form has no backend yet. To connect it, set `data-endpoint` on the `<form class="signup__form">` in `index.html` to your mailing list's POST URL, for example Klaviyo, Formspree or a Shopify customer form proxy. `main.js` sends `FormData` with an `email` field and expects a 2xx response.

While `data-endpoint` is empty, the form shows the success state without sending anything, so the page can be reviewed. It logs the address to the browser console.

## Environment variables

None. The page is static and reads no environment variables or secrets.

## Deployment

The site is served by GitHub Pages from the root of the `main` branch, on the custom domain in `CNAME` (`www.candoproject.co`). A push to `main` updates the live site.

## Contributing

See the [contributing guide](https://github.com/sudo-poc/.github/blob/main/CONTRIBUTING.md).
