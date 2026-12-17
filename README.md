# Zingen

**English** · [Português](./README.pt-BR.md) · [Live demo](https://paulfms.github.io/projeto-zingen-frontend/)

## About

A karaoke app landing page presents singing features, subscription tiers, and download options. Follow the navigation from product highlights to pricing.

## Screenshots across devices

![Zingen · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Mobile |
| --- | --- |
| ![Zingen · Tablet](./docs/screenshots/tablet.jpg) | ![Zingen · Mobile](./docs/screenshots/mobile.jpg) |

## Technologies and structure

| Location | Responsibility |
| --- | --- |
| [`index.html`](./index.html) | Places product features, plan details, and download calls to action in a single document. |
| [`styles`](./styles) | Section styles control typography, artwork placement, and pricing cards. |

[Original project notes and acknowledgments](https://github.com/paulfms/projeto-zingen-frontend/blob/53ef38be244356f6affbdb9d18a8e28d84dbfb31/README.md)

## How to test locally

From the repository root, serve the files with Python 3 and open <http://localhost:8000>.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Use the navigation to reach pricing and compare the benefits listed for each plan.
