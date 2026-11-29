# Bootstrap class practice: developer portfolio: my answers

## 1. Which Bootstrap classes controlled the layout of the hero?
`container`, `row`, `g-4`, `align-items-center`, and `col-lg-6` controlled the hero layout.

## 2. Which classes changed the layout of the service items at different widths?
The classes changed the layout of the service items at different widths `row` and `g-4` on `.service-list`, with `col-sm-6` and `col-lg-4` on each service column.

## 3. Which values did you check in each progress bar?
I checked that the visible percentage text (`90%`, `85%`, `80%`), `aria-valuenow` (`90`, `85`, `80`), and `.progress-bar` `style="width: ...%"` all matched.

## 4. Which classes controlled the grid of projects?
`row` and `g-4` on `.project-list`, with `col-md-6` on each `.project-item`.

## 5. Which styles did you keep in `custom.css`, and why?
Bootstrap handled the layout and responsive grid, so `custom.css` only styled visual details specific to Maya's portfolio.

## 6. Which section pattern can you use again in your own portfolio?
I can reuse `row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4` with `card h-100` for repeated cards.
