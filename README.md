# 500 Error Page

![Stack](https://img.shields.io/badge/Stack-HTML%20%2F%20CSS-0552df?style=flat-square) ![Project type](https://img.shields.io/badge/Project%20type-Page%20template-0f3cb0?style=flat-square)

[Prerequisites](#prerequisites) · [Walkthrough](#step-by-step-walkthrough) · [File flow](#how-the-files-fit-together) · [Troubleshooting](#troubleshooting)

---

A standalone HTML/CSS template for a server-error screen. Preview by opening `index.html` in a browser. The template displays the message but does not set an HTTP status; configure your own server or framework to return HTTP 500 when using it as an error page.

## Files

- `index.html`: page markup and artwork.
- `style.css`: page styling.
- `script.js`: accompanying JavaScript.

## Prerequisites

A modern browser. No package installation is needed for the template preview.

## Step-by-step walkthrough

1. Clone or download the repository.
2. Keep `index.html`, `style.css`, and `script.js` together.
3. Open `index.html` and check the error heading, illustration, and readability at desktop and mobile widths.
4. When integrating it, serve assets from the expected location and configure the server to return HTTP 500. Verify the status separately from the rendered page.

## How the files fit together

| Path | Role |
| --- | --- |
| [`index.html`](index.html) | Error-page markup and illustration |
| [`style.css`](style.css) | Presentation |
| [`script.js`](script.js) | Accompanying browser script |

`index.html` defines the error screen, `style.css` handles presentation, and `script.js` is the associated browser script.

## Troubleshooting

<details>
<summary>Common preview and setup issues</summary>

If the screen looks unstyled, verify the stylesheet path and check the browser console for missing files.

</details>

## Scope and limitations

> [!NOTE]
> This template does not generate HTTP errors or diagnose their cause.
