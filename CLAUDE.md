# Instructions for working in this repo

This repo is a set of guides written by hand as HTML pages, and GitHub Pages
serves the files exactly as they are. `README.md` has the full steps, the page
skeleton and the entry for the home page. Read it before you add or change a
guide.

## Rules

- **Write guides as HTML, not Markdown.** Do not write a guide as a `.md`
  file, and do not convert Markdown into HTML with a script.
- **Each guide is a folder of its own.** A new guide is a folder in the top
  folder of the repo, such as `my-guide/`, and the page is the `index.html`
  file inside it. Do not put a guide page directly in the top folder.
- **Do not add a build step.** There must be no `package.json`, no generator
  script and no GitHub workflow. The files that are committed are the files
  that get served.
- **Every new guide needs an entry in `index.html`.** The home page is a list
  kept by hand, so a guide that is not added to it cannot be found. The newest
  guide goes at the top.
- **Start from the skeleton in `README.md`.** It gives the page the shared
  header, the list of sections on the left and the shared look from
  `style.css`.
- **Keep the list of sections in step with the headings.** Each entry in
  `<nav class="toc">` points to the `id` of a heading on the same page. When
  you add, rename or remove a heading, update the list too.
- **Keep the files of one guide inside its folder.** A small amount of CSS or
  JavaScript goes inside the page. Larger scripts, images or data go next to
  the guide's `index.html`, and the page links to them by name alone, such as
  `chart.js`.
- **Never start an address with a slash.** The site lives under
  `/exploration-guides/`, so `/style.css` does not load. A guide reaches the
  shared files with `../style.css` and `../index.html`.
- **Write the file name in full when you link to a page.** Write
  `my-guide/index.html`, not `my-guide/`, so that the link also works when the
  files are opened straight from disk.
- **Change `style.css` only for something every guide should get.** A style
  that only one guide needs belongs in that guide.
- **Do not rename a published guide.** The folder name is the address of the
  page, so a new name breaks every link to it.
- **Do not delete `.nojekyll`.** It tells GitHub Pages to serve the files
  without changing them.
- **Everything in this repo is public once it is pushed.** Do not put private
  details in any file, and ask before you push.

## Checking a guide

Open the guide's `index.html` in a browser and check three things before you say it is
finished. Every entry in the list of sections must jump to its heading. The
link in the header must go back to the home page. The page must read well at a
narrow width, with wide tables scrolling sideways inside `table-wrap`.
