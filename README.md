# Exploration guides

This repo holds a set of guides written directly as HTML pages. GitHub Pages
serves the files exactly as they are, so there is no build step and nothing to
install.

## What is in the repo

- `index.html` is the home page, and it lists every guide.
- `style.css` holds the look that the pages share.
- Each guide is a folder of its own, for example
  `explorations-wasm-transcribe/`. The page is the `index.html` file inside
  the folder, and any other files the guide needs sit next to it.
- `.nojekyll` is an empty file that tells GitHub Pages to serve the files
  without changing them. Please do not delete it.

## Adding a new guide

1. Create a new folder in the top folder of the repo. Use a short lowercase
   name with dashes between the words, for example `my-new-guide/`. The folder
   name becomes the address of the page, so do not rename it after it is
   published.
2. Create `index.html` inside that folder. Start from the skeleton below, or
   copy `explorations-wasm-transcribe/index.html` and replace its content.
3. Add an entry for the guide to the list in `index.html`. The newest guide
   goes at the top of the list.
4. Open the file in a browser to check it, then commit and push to `main`. The
   site updates a minute or two after the push.

### The skeleton for a guide page

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>My new guide · Exploration guides</title>
<link rel="stylesheet" href="../style.css">
</head>
<body>
<header class="site-header">
  <a href="../index.html">Exploration guides</a>
</header>
<div class="layout">
<nav class="toc" aria-label="On this page">
<p class="toc-title">On this page</p>
<ul>
<li class="toc-level-2"><a href="#first-section">First section</a></li>
<li class="toc-level-3"><a href="#a-smaller-part">A smaller part</a></li>
</ul>
</nav>
<main class="guide">
<h1>My new guide</h1>
<p class="meta">Added on <time datetime="2026-12-13">2026-12-13</time></p>

<h2 id="first-section"><a class="anchor" href="#first-section">First section</a></h2>
<p>The text of the section goes here.</p>

<h3 id="a-smaller-part"><a class="anchor" href="#a-smaller-part">A smaller part</a></h3>
<p>More text goes here.</p>
</main>
</div>
</body>
</html>
```

The two addresses that start with `../` point one folder up, to the shared
`style.css` and to the home page. They are the same in every guide.

The list of sections on the left is written by hand. Each entry in it must
point to the `id` of a heading on the page, so when you add, rename or remove a
heading, change the list to match. If a guide has no list of sections, leave
out the whole `<nav class="toc">` block and the text moves to the middle of the
page.

### The entry in `index.html`

```html
<li>
<a class="guide-link" href="my-new-guide/index.html">My new guide</a>
<p class="meta"><time datetime="2026-12-13">2026-12-13</time></p>
<p class="summary">One or two sentences that say what the guide covers.</p>
</li>
```

### Tables and code samples

Put every table inside `<div class="table-wrap">`, so that a wide table scrolls
sideways on a small screen instead of stretching the page.

A code sample goes inside `<pre><code>`. Any `<`, `>` or `&` in the code must be
written as `&lt;`, `&gt;` and `&amp;`. The sample shows in one colour unless you
wrap parts of it in `<span>` tags with the colour classes listed at the bottom
of `style.css`, such as `hljs-keyword`, `hljs-string` and `hljs-comment`.

## Interactive guides

A guide can contain its own styles and scripts, because every file is served as
it is.

- A small amount of CSS or JavaScript can go straight into the page, inside
  `<style>` and `<script>` tags.
- Larger files that belong to the guide, such as scripts, images or data, go
  in the guide's own folder, next to its `index.html`. The page then links to
  them by name alone, for example `chart.js` or `images/diagram.png`.
- Never start an address with a slash. The site lives under
  `/exploration-guides/`, so an address such as `/style.css` points to the
  wrong place and the file does not load. Write `../style.css` instead.
- Write the file name in full when you link to a page, such as
  `my-new-guide/index.html` and not `my-new-guide/`. The short form works on
  the published site, but it does not open the page when you open the files
  straight from your disk.
- Change `style.css` only for something that every guide should get. A style
  that only one guide needs belongs in that guide.

## Publishing

The site is published by GitHub Pages from the `main` branch. This needs a
one-time setting on GitHub. Open **Settings → Pages**, set **Source** to
**Deploy from a branch**, and choose `main` with the `/ (root)` folder.

Every file in the repo is public once it is pushed, and that includes this
README.
