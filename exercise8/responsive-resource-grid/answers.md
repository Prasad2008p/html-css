# CSS Grid and media queries: my answers

## 1. Which element is the grid container on this page?
(line11)<section class="resource-grid" aria-label="Learning resources"> is the grid container on this page.

## 2. Which elements are the grid items?
The five <article class="resource-card"> elements inside (line20)<section class="resource-grid"> are the grid items.

## 3. What does `1fr` mean in this grid?
(line111) and (line125)1fr stands for one fraction of the available free space in the grid container.

## 4. Why does the highlighted card need a reset in the phone media query?
On wider screens, (line21).resource-card.highlight-resource has (line92) telling CSS Grid to stretch that card across two columns.

## 5. Why must you test the same page at more than one width of the browser window?
I must test the same page at multiple browser widths because a layout that looks balanced at one viewport size is able to break, clip, or become awkward to read as the available space shrinks or expands.

## 6. Which change did you make? What changed in the browser, and which CSS property or media query caused it?
i switched from a blue/slate palette to a green theme ( #15803d / #14532d) and the first card (Responsive layout guide) stands out as a dark green feature block with light green/white text. the css property that cause it is background-color.
