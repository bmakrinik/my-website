# makrynikolas.com

Source for [www.makrynikolas.com](https://www.makrynikolas.com), the personal website of Babis Makrynikolas: product builder and writer.

The site is plain HTML and CSS with a little inline JavaScript. There is no build step, framework or package manager. It is served by GitHub Pages from this repository, with the custom domain set in `CNAME`.

## What's on the site

The home page (`index.html`) is a single page with five tabs:

| Tab      | Contents                                                                                   |
| -------- | ------------------------------------------------------------------------------------------ |
| About    | Short bio: current role, past roles, education, writing.                                   |
| Projects | Cards linking to a page for each project (currently Verdict and Dog-ear).                  |
| Writing  | Latest posts from the [Rubik's Cube](https://bmak.substack.com) Substack, loaded at runtime. |
| Talks    | Links to recorded talks and podcasts.                                                      |
| Links    | Substack, LinkedIn, Twitter / X, GitHub.                                                   |

Each project also has its own page:

- [`/verdict/`](https://www.makrynikolas.com/verdict/): one prioritized queue for everything AI agents and tools need you to decide or review.
- [`/dog-ear/`](https://www.makrynikolas.com/dog-ear/): an offline-first reading app with an AI-picked Weekly Digest.

## Repository layout

```
.
├── index.html          Home page (all tabs, plus the tab and RSS scripts)
├── styles.css          Shared stylesheet for every page
├── verdict/index.html  Verdict project page
├── dog-ear/index.html  Dog-ear project page
├── images/
│   ├── verdict/        Icon and screenshots for Verdict
│   └── dog-ear/        Icon and screenshots for Dog-ear
└── CNAME               Custom domain for GitHub Pages
```

## How it works

- **Tabs.** All sections live in `index.html`. A small script shows one section at a time and keeps the URL hash in sync, so links such as `/#projects` open the right tab (the project pages' "back" link uses this).
- **Writing feed.** The Writing tab fetches `https://bmak.substack.com/feed` through the [rss2json](https://rss2json.com) API in the browser and renders each post with its title, thumbnail and an excerpt. If the request fails, it shows a link to the Substack instead.
- **Styling.** One stylesheet, `styles.css`, with the EB Garamond font from Google Fonts. Colors are CSS variables in `:root`. The file is split into commented sections (Layout, Header, Tab nav, Writing & Talks, Projects list, Project pages, Responsive, and so on).
- **SEO and sharing.** Every page has a meta description, a canonical URL, Open Graph and Twitter card tags, and JSON-LD structured data (`Person` on the home page, `SoftwareApplication` on project pages).
- **Analytics.** Google Analytics (gtag) is included in the `<head>` of every page.

## Running locally

Paths are root-relative (`/styles.css`, `/images/...`), so serve the folder rather than opening the files directly:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

The Writing tab needs an internet connection to load posts.

## Making changes

- **Edit text:** change the relevant section in `index.html` (or the project page) and commit.
- **Add a talk or link:** copy an existing `<li>` in the Talks or Links section.
- **Add a project:**
  1. Create `<project>/index.html`, starting from an existing project page so it keeps the head tags, analytics and layout.
  2. Put its icon and screenshots in `images/<project>/`.
  3. Add a card to the Projects list in `index.html`, and an entry to `subjectOf` in the home page's JSON-LD.
- **Styling:** edit `styles.css`; the change applies to every page.

## Deployment

The site is published by GitHub Pages from this repository: changes go live once they reach the branch Pages publishes from (set under Settings → Pages). The custom domain is `makrynikolas.com` (see `CNAME`), and pages declare `https://www.makrynikolas.com` as their canonical URL.
