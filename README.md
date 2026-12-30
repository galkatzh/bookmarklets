# Bookmarklets

Small tools that live in your bookmarks bar. The catalog is at <https://bookmarklets.galk.cc>.

Each bookmarklet has its own installer page: an `.html` file in this folder with a
link you drag to the bookmarks bar. The index page (`index.html`) finds the installers and lists
them on its own, so adding a bookmarklet never means editing the index.

## Bookmarklets

| Bookmarklet | Installer | What it does |
| --- | --- | --- |
| ChatGPT Tree Explorer | `chatgpt-tree-explorer.html` | Shows every branch of a ChatGPT conversation in a side panel, jumps to any message in it, and exports it. |
| Gmail LaTeX | `gmail-latex-bookmarklet.html` | Turns LaTeX in a Gmail draft into equation images. |
| Summarize links and videos | `pick-link-summary-bookmarklet.html` | Summarizes a clicked link, or a YouTube video from its transcript. |
| SymboLENS | `symbolens.html` | On an arXiv HTML paper, shows where a hovered symbol is defined and previews linked theorems, equations and citations. |

### ChatGPT Tree Explorer

Clicking a message in the tree sets `?messageId=<id>` on the ChatGPT address and sends `popstate`, so
ChatGPT's own router opens that branch and scrolls to the message without a reload. This is the link
its history search uses. It replaced clicking the "Previous/Next response" buttons, which no longer
cover edited prompts. If ChatGPT doesn't react, the panel offers a link that reloads the page there.
Opening a branch this way changes only the page: ChatGPT goes back to the latest branch on reload.

### SymboLENS

SymboLENS works on the HTML versions of arXiv papers (`arxiv.org/html/<id>`) and on
`ar5iv.labs.arxiv.org`. Clicking the bookmark again turns it off. It also comes as a userscript
that starts on every such paper. Everything runs in the browser and the paper is never sent anywhere.

Its installer doesn't follow the page layout below. It keeps its own layout, with a demo paper the
lens runs on, its own copy buttons for the bookmarklet and the userscript, and no `installer.js`.
Its colors match `style.css` but are set in the page itself. The page holds the code three times:
minified in the drag button's `href` and in the script that runs the lens on the demo paper, and
readable in the userscript string. Change all three together when updating it. The code still uses the
`window.MathLens` global and the `mathLens.contextLevel` storage key from its earlier name.

## Adding a bookmarklet

Add an installer page to the root of the repo. Put these tags in its `<head>`:

```html
<meta name="bookmarklet:name" content="Short name">
<meta name="description" content="One or two sentences on what it does and how to use it.">
<meta name="bookmarklet:works-on" content="Which sites or pages it runs on">
<meta name="bookmarklet:data" content="What, if anything, leaves the browser and where it goes">
```

| Tag | Required | Shown on the index as |
| --- | --- | --- |
| `bookmarklet:name` | Yes. Pages without it are not listed. | Card title |
| `description` | Recommended | Card text |
| `bookmarklet:works-on` | Recommended | "Works on" line |
| `bookmarklet:data` | Recommended | "Data" line |

Values are plain text. Cards are sorted by name.

## Page layout

All pages share `style.css`, a minimal layout with warm colors and automatic dark mode, and the
`favicon.svg` tab icon. Link both in the installer's `<head>` and use this structure for the body:

```html
<link rel="icon" href="favicon.svg" type="image/svg+xml">
<link rel="stylesheet" href="style.css">
…
<main>
  <p class="back"><a href="./">← All bookmarklets</a></p>
  <h1>Short name</h1>
  <p class="lead">One line on what it does.</p>

  <div class="install-box">
    <a class="bookmarklet" href="javascript:…">Bookmark name</a>
    <p class="hint">Drag this button to your bookmarks bar.</p>
  </div>

  <ol>
    <li>How to use it, step by step.</li>
  </ol>

  <p class="note">What data leaves the browser, and any caveats.</p>
</main>
<script src="installer.js"></script>
```

`installer.js` adds a "Copy code" button under the drag button, with instructions for adding the
bookmarklet on iPhone and iPad, where links can't be dragged to a bookmarks bar. It also shows a hint
instead of running the bookmarklet when its button is clicked on the installer page.

Page-specific rules can go in a small `<style>` block after the stylesheet link.

The drag button's `href` must hold the full `javascript:` URL in the HTML itself, not one set by a
script. The index reads it from there to build the bookmarks file.

## Editing a bookmarklet's code

An installer can keep its bookmarklet's readable code in a block that doesn't run on the page:

```html
<script id="bookmarklet-source" type="text/plain">
(function () {
  …
})();
</script>
```

After editing it, run `python3 tools/build-bookmarklets.py` from the repo root. It encodes the code
and writes it into the drag button's `href`. The ChatGPT Tree Explorer and the summarizer keep their
source this way.

## Bookmarks file

The index offers a bookmarks-file download. Each bookmarklet on the index has an "Include in
download" checkbox, ticked by default, and the link builds a standard bookmarks file (the format
browsers import from their bookmark manager) from the ticked ones. They sit in a folder
marked as the bookmarks toolbar. Firefox honors that marker when restoring a full backup, but a
regular import in Firefox or Chrome may still put them in a folder. Each bookmark is named after its drag button's label and gets an icon: the first letter of
`bookmarklet:name` on a terracotta square. Browsers give bookmarklets dragged to the bar a generic
icon, but an imported file can carry its own. Firefox should show these icons; other browsers may
ignore them.

## How the index finds installers

GitHub Pages builds this site with Jekyll. The front matter at the top of `index.html` makes Jekyll
write the list of every `.html` file in the site into the page. When the index loads, it fetches
each of those files, keeps the ones that have `bookmarklet:name`, and builds a card from their tags.

This only works on the built site. Opening `index.html` straight from disk shows a message instead
of the list. To preview locally, install Jekyll 3.10 (the version GitHub Pages uses) and run:

```sh
jekyll serve
```

Don't add a `.nojekyll` file: it turns off the Jekyll build and the index would find nothing.
