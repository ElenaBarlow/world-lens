# World Lens: weekly newsletter email

An editorial newsletter email, written by hand in HTML with no framework and no build step.

Four sections, News, Lifestyle, Trends and Travel, in a table layout with inline styles, conditional comments for Outlook, and one 600px breakpoint that stacks the two-column rows into a single column on a phone.

`index.txt` is the plain-text version, with each section as a link rather than an image, so it still reads with images turned off.

**Live:** https://world-lens-newsletter.pages.dev

## Viewing it locally

There is no build step. Serve the folder:

```bash
npx serve .
```

Or open `index.html` directly in a browser.
