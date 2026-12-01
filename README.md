# Portfolio site

Static portfolio deployed through GitHub Pages.

## Structure

- `index.html` contains the page shell and the order of its sections.
- `_includes/header.html` and `_includes/footer.html` contain the shared site header and footer.
- `_includes/sections/` contains the hero, about, skills, work, and experience sections.
- `styles.css` contains the page styles.

Edit a section in its include file; GitHub Pages uses Jekyll to assemble the files into the published page.

## Preview

With Jekyll installed, run `jekyll serve` from the repository root and open `http://127.0.0.1:4000`. Opening `index.html` directly or serving it without Jekyll will show the include tags instead of assembling the page. GitHub Pages also builds the includes automatically when publishing from the repository branch.
