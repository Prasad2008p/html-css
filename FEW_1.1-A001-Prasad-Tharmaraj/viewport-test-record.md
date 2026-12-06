# Viewport test record

Test both websites before you submit them. In the "Result" column, write what you saw, not only a check mark.

## My Portfolio

| Width | Check | Result |
| --- | --- | --- |
| 390px | Navigation, text, images, section order, sideways scrolling | Navbar collapsed cleanly into the hamburger toggle button and expanded smoothly when tapped; sticky header stayed pinned at the top with a solid white background. Hero image (images/Prasad.png) and Forward College photo (images/forward-college.png) scaled to full column width without clipping. All 5 sections stacked in order (Hero, My Experience, Skills, About Me, Contact) with readable text and zero sideways scrolling.|

| 768px | Tablet spacing, repeated items, image sizes | Experience cards (row-cols-md-3) switched into 3 equal-height side-by-side columns with balanced g-4 gutters. Skills badges displayed in a neat 3-column row (row-cols-sm-3), and the About Me text and campus photo sat cleanly side-by-side (col-md-6) with comfortable py-5 vertical padding.|

| 1200px | Desktop layout, line length, spacing | Full horizontal navbar links displayed on the right without collapsing. Hero split into two balanced columns (col-lg-6) inside the centered Bootstrap .container, keeping paragraph line lengths comfortable to read. Contact form stayed centered (col-lg-8) with clear spacing above the footer.|

Links that I tested:

[Write each link that you tested.]
1)Navbar brand (Prasad.) — scrolled cleanly back to the top of the page.

2)Navbar anchor links (#projects, #skills, #about, #contact) — jumped smoothly to each section without the sticky navbar covering the section headings.

3)Hero CTA buttons (Explore My Work -> #projects, About Me -> #about) — scrolled to the matching sections.

4)Contact buttons and footer link (mailto:hipi0601@gmail.com and [https://github.com/Prasad2008p](https://github.com/Prasad2008p)) — opened email client / GitHub profile in a new tab.

5)Back to Top button (&uarr; Top -> #) — smoothly scrolled back to the top of the page.

Images that I checked:

1)images/Prasad.png — loaded cleanly in the Hero section; checked and verified descriptive alt text (alt="Photo of Prasad").

2)images/forward-college.png — loaded cleanly in the About Me section; checked and verified descriptive alt text (alt="Forward College campus").

One fix that I made after the tests:

1)Problem: When testing anchor links (#skills, #about, #contact) after adding sticky-top to the <header>, the fixed navbar covered the top of the section headings, and page content bled behind the transparent header while scrolling. Also, small mobile screens showed slight horizontal overflow.

2)Change: Added bg-white to <header class="border-bottom sticky-top bg-white"> in index.html, and added scroll-margin-top: 75px; on section plus overflow-x: hidden; on body in custom.css so headings stop cleanly below the sticky navbar with no sideways scrolling.

## Website of Interest

| Width | Check | Result |
| --- | --- | --- |
| 390px | Navigation, text, images, section order, sideways scrolling | Navigation links stacked vertically in a single column so they were easy to tap on mobile without crowding. Hero banner, service cards, and certificate boxes switched from multi-column grids to a single-column (1fr) stack. Text remained readable with comfortable side padding, images fit inside their containers, and there was no sideways scrolling.|

| 768px | Tablet spacing, repeated items, image sizes | Navigation bar displayed horizontally with balanced spacing. Service and feature cards adjusted cleanly at the 900px tablet breakpoint (2 columns / wrapped Flexbox items) with consistent gaps, and images scaled proportionally without stretching.|

| 1200px | Desktop layout, line length, spacing | Centered container kept content aligned with generous margins on wide screens. Service cards and "Why Choose Us" features displayed in a balanced 3-column CSS Grid (repeat(3, 1fr)), line lengths stayed concise inside cards and paragraphs, and the Contact Us form inputs aligned cleanly.|

Links that I tested:
1)op navigation links across all five pages (index.html, about.html, why-choose-us.html, certificate.html, contact.html) — verified every page opened properly and the active/current page navigation worked from every page.

2)Hero and page CTA buttons (Get a Free Quote / Contact Us linking to contact.html) — navigated directly to the Contact Us inquiry page.

3)Footer links across all five pages — verified all page links worked consistently without broken paths.

Images that I checked:

1)Hero / pest control inspection images on index.html and about.html — loaded properly with max-width: 100% so they never overflowed on mobile; updated generic alt text to clear descriptions of the inspection and Penang pest control service.

2)Certificate / license visual on certificate.html — loaded cleanly and remained legible at 390px, 768px, and 1200px with descriptive alt text explaining the pest control certification.

One fix that I made after the tests:

1)Problem: At 390px mobile width, the 3-column CSS Grid (grid-template-columns: repeat(3, 1fr)) squeezed the service cards too narrowly and caused horizontal sideways scrolling, while the horizontal navigation links wrapped awkwardly.

2)Change: Added @media (max-width: 900px) and @media (max-width: 600px) breakpoints in custom.css to switch the card grids to grid-template-columns: 1fr and stack the navigation links vertically on small screens, eliminating sideways scrolling.