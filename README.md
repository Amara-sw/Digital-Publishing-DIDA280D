# Digital-Publishing-DIDA280D
# What Remains in Sight — Poetry Collection

Final project for DIDA 280D, Unit Two: Web Collection.

## Site structure

All site files live in `docs/`, which is the folder GitHub Pages serves.

- `docs/index.html` — homepage
- `docs/collection.html` — list of works with descriptions and links
- `docs/poemOne.html` — The Red Wheelbarrow (William Carlos Williams)
- `docs/poemTwo.html` — Hope is the thing with feathers (Emily Dickinson)
- `docs/poemThree.html` — Four ducks on a pond (William Allingham)
- `docs/poemFour.html` — [Poem Four]
- `docs/poemFive.html` — [Poem Five]
- `docs/about.html` — about the curator and the collection
- `docs/citations.html` — works, images, and tools cited
- `docs/css/style.css` — the single stylesheet
- `docs/images/` — all site images

## Design notes

- Bootstrap 5.3.3 is loaded from jsDelivr via CDN.
- All layout, spacing, alignment, and component styling is done with Bootstrap
  utility classes and components (navbar, card, grid).
- `css/style.css` contains only custom font-family, font-weight, font-style,
  color, background-color, border, and box-shadow rules, per assignment limits.
- Accessibility: semantic headings, alt text on all images, aria-labels on
  landmarks and nav, and fully written-out link text.

## Bootstrap components used

- Navbar — https://getbootstrap.com/docs/5.3/components/navbar/
- Card — https://getbootstrap.com/docs/5.3/components/card/
- Grid / Container — https://getbootstrap.com/docs/5.3/layout/grid/