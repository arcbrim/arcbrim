# arcbrim.com

Arcbrim LLC holding company website. Built with [Astro](https://astro.build). Hosted on Hostinger.

## Stack

- **Framework**: Astro 4
- **Fonts**: Cormorant Garamond (display) + Jost (body) via Google Fonts
- **Hosting**: Hostinger (static output)
- **Source control**: GitHub

## Local Development

```bash
# Install dependencies
npm install

# Start dev server (localhost:4321)
npm run dev
```

## Build & Deploy

```bash
# Build for production
npm run build
```

Output goes to `dist/`. Upload the contents of `dist/` to Hostinger via FTP or connect your GitHub repo for auto-deploy.

## Adding a New Portfolio Entity

Open `src/pages/index.astro` and add a new object to the `entities` array:

```js
{
  name: 'Arcbrim [New Entity]',
  logo: '/images/arcbrim-newentity-logo.png',
  description: 'One sentence description.',
  url: 'https://arcbrimnewentity.com',
  accentColor: '#HEXCODE',
}
```

Place the logo file in `public/images/`.
