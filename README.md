# HuePDF

A browser-based PDF color editor. Files are processed locally.

## Use

1. Open a PDF or try the built-in sample.
2. Click the preview to sample a color. Choose the replacement with the color picker or enter a hex value.
3. Enable **Text only** to keep images, shapes and backgrounds unchanged. Leave it off to replace matching colors across supported content.
4. Adjust tolerance and select all pages, the current page or a range such as `1, 3-5`.
5. Check the preview and download a new PDF.

The editor updates PDF drawing commands so existing selectable text and vector graphics remain intact. Text baked into scans, images or outlines is outside the scope of Text only. Some PDFs use unsupported color spaces, inline images or gradients that may remain unchanged.

## Development

Use Node.js 24 or newer with npm.

```sh
npm ci
npm run dev
```

Run `npm test` for PDF content tests. With the development server running on port 5173, run `npm run test:browser` for preview and download checks. Browser tests use Microsoft Edge by default. Set `BROWSER_CHANNEL` to another installed Playwright Chromium channel if needed.

Run `npm run build` to generate the static site in `dist/`.

