# Payanam starter

A ready-to-publish site for writing down what you learn, built on [Astro](https://astro.build) and the [Payanam](https://github.com/bitpayanam/payanam) theme. Light and dark, fast on phones, no JavaScript unless a page needs it.

> [!NOTE]
> **In preparation.** This template opens with Payanam 0.1.0, **planned for March 2027**. Until then it holds no site: please wait before using **Use this template**.
> To hear when it is ready: **Watch → Custom → Releases** on [payanam](https://github.com/bitpayanam/payanam).

## Start in three steps (from 0.1.0)

1. **Use this template** and create your repository. Name it `<you>.github.io` for a site at `https://<you>.github.io`, or any name for `https://<you>.github.io/<name>/`.
2. In the new repository: **Settings → Pages → Source: GitHub Actions**.
3. Edit `site.config.ts` on GitHub (title, author, menu) and commit. The site builds and goes live in about two minutes.

No address to set: the deploy workflow works it out from the repository's name.

## What will be in it

```text
payanam-starter/
├── site.config.ts          your site in one file: title, menu, and each feature switched on or off
├── src/content/
│   ├── posts/              your posts in Markdown or MDX; demo posts show every feature
│   ├── pages/              About, Now and other pages
│   └── …                   notes, til, paths, projects and a few .yaml lists, for the features you switch on
├── public/                 favicon and files served as they are
└── .github/workflows/      deploy.yml: build and publish to GitHub Pages
```

The demo content shows each feature once. When you are ready, `npm run fresh` removes it and leaves empty folders for your own writing.

## Licence

Code: [MIT](LICENSE). Demo content: CC0, so it can be reused or deleted freely.
