# Project plan

Use this plan before and during project week. Keep the notes short, so that you can change them while you build.

## My Portfolio

| Decision | Your plan |
| Site purpose | Introduce myself, showcase my Software Engineering studies, and highlight my hands-on work experience |

| Audience | Lecturers, classmates|

| five sections | Five sections on one page (index.html): Hero, My Experience (#projects), Skills (#skills), About Me (#about), and Contact (#contact).|

| Colors and fonts |Clean light slate/white (#ffffff, #f8f9fa), dark charcoal (#212529), and Bootstrap primary blue (#0d6efd) accents with Bootstrap's default system sans-serif font stack. |

| Layout method | Bootstrap 5.3.9 grid system (container, row, col-lg-6, row-cols-md-3), Flexbox utilities (d-flex), and custom CSS rules (custom.css).|

| Main responsive change | Navbar collapses into a hamburger menu below 992px (navbar-expand-lg), and the 3-column experience cards stack into 1 column on mobile (row-cols-1).|

| Page or section | Main content | Asset needed |

| 1(hero) |Greeting, Penang location badge, short intro (Forward College, retail, pest control), CTA buttons, and profile photo. | images/Prasad.png|

| 2(My Experience) | 3 cards covering Pest Control (rats, cockroaches, termites), Durian Farm Caretaker (Balik Pulau), and Retail Store (Colegacy).| None|

| 3(Skills) | Front-end web developer summary and 3 trait cards (Hardworking, Patient, Trustworthy).| None|

| 4(About me) |Background on studying Software Engineering at Forward College (HTML, CSS, Flexbox, Bootstrap) and campus photo. | images/forward-college.png|

| 5(Contact & Footer) | Direct email (hipi0601@gmail.com), GitHub link ([github.com/Prasad2008p](https://github.com/Prasad2008p)), contact form, and back-to-top button.| None|

## Website of Interest

| Decision | Your plan |

| Topic |Local residential and commercial pest control services in Penang (Penang Shield Pest Control). |

| Site purpose | Inform homeowners and business owners about common pests, safe treatment methods, certifications, and how to book an inspection.|

| Audience | Lecturers, classmates|

| Five pages | Five separate HTML pages: Home (index.html), About Us (about.html), Why Choose Us (why-choose-us.html), Certificate (certificate.html), and Contact Us (contact.html).|

| Colors and fonts | Trustworthy navy blue, slate grey, crisp white backgrounds, and clean sans-serif typography for high readability.|

| Layout method | Semantic HTML5 (header, nav, main, section, footer) paired with custom.css using Flexbox and CSS Grid.|

| Main responsive change | Multi-column service/feature grids and horizontal nav links stack vertically on smaller viewports using @media breakpoints at 900px and 600px.|

| Page or section | Main content | Asset needed |

| 1(index.html) | Hero banner with Penang pest control headline, overview of target pests (rats, cockroaches, termites), and quote CTA button.| none|

| 2(about.html) | Company background, local Penang service coverage, and commitment to safe pest management.| none|

| 3(why-choose-us.html) | Key benefits: fast response in Penang, eco-friendly treatments, trained technicians, and transparent pricing.| Simple check/shield icons or CSS badges|

| 4(certificate.html) | Licensed pest control operator credentials, safety compliance standards, and quality guarantees.| none|

| 5(contact.html) | Service inquiry form (name, phone, pest type, message), Penang location info, and direct phone/WhatsApp contact details.| none|

## Asset list

Write each image, icon, font or other asset that you use from another source.

| Site | File name or asset | Where it came from | Permission or license note | How it is used |

| My Portfolio | images/Prasad.png| Personal photo taken by me| Owned by me (personal photo)| Displayed in the Hero section right column (col-lg-6).|

| My Portfolio | images/forward-college.png| Forward College Logo| Used for educational coursework portfolio| Displayed in the About Me section beside my bio.|


| Website of Interest | Unicode symbols / simple SVG icons (&uarr;, checkmarks)| Standard HTML entities / custom inline SVG| Public domain / self-written| Used for the Back to Top button and feature highlights.|

## Problems to check early

| Problem | How you check it | Fix or backup plan |
| --- | --- | --- |
| Broken image paths | Open every page via Live Server and check the browser DevTools Console (F12) for 404 Not Found errors.| Ensure relative paths match exact folder and file names (images/Prasad.png, lowercase extensions) without leading / slashes.|

| Navigation links | Click every navbar link, CTA button, and footer link on desktop and mobile views.| erify matching id attributes (#projects, #skills, #about, #contact) on portfolio sections and exact .html filenames on the 5-page site.|

| Mobile layout | Use Chrome/Edge DevTools Device Toolbar (375px mobile and 768px tablet widths) and scroll horizontally.| Add overflow-x: hidden, ensure images have w-100 / max-width: 100%, and verify mobile navbar toggler works with bootstrap.bundle.min.js.|

| Missing content | Review all sections against the assignment checklist to ensure no placeholder text ("Lorem ipsum") or empty tags remain.| Replace any draft text with real details (Forward College, Balik Pulau, Colegacy, Penang pest control services) and check alt text on all images.|

## Presentation notes

Keep these notes with your submission. They help you in your presentation. In the presentation, you must also answer questions and do a live code task without AI help.

### My Portfolio

- Purpose of the site:A clean, responsive personal portfolio website introducing myself as a Software Engineering student at Forward College in Penang and highlighting my real-world work experience in pest control, durian farm caretaking, and retail.

- One design choice:Alternating light (bg-light) and white section backgrounds with py-5 padding and a sticky-top white navbar so each section is clearly separated and easy to navigate while scrolling.

- The HTML or CSS that I show, and why it gives this result:In #projects, I use <div class="row row-cols-1 row-cols-md-3 g-4"> with <article class="card h-100">. row-cols-1 stacks the three experience cards into a single column on mobile screens, row-cols-md-3 arranges them into three equal columns on medium/desktop screens (>=768px), and h-100 forces all three cards to match the same height regardless of text length.

### Website of Interest

- Purpose of the site:A five-page informational website for a local Penang pest control company (Penang Shield Pest Control) designed to explain common pest treatments, build customer trust through licensing/certifications, and capture service inquiries.

- One design choice:Splitting the content into five focused pages (index.html, about.html, why-choose-us.html, certificate.html, contact.html) with a consistent header and footer so visitors can quickly jump to certifications or contact details without scrolling through a long page.

- The HTML or CSS that I show, and why it gives this result:In custom.css, I use CSS Grid (display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px;) with @media (max-width: 900px) and @media (max-width: 600px) rules. On desktop, service cards sit side-by-side in three equal 1fr columns; when the screen narrows below 600px, the media query switches grid-template-columns to 1fr so text stays readable on phones.

### One technical fix

- The site, and the layout or responsive problem:On My Portfolio, clicking anchor links in the sticky-top navbar (like #skills or #about) caused the top of the section heading to hide underneath the fixed header, and small mobile screens had slight horizontal scrolling.

- The code that I changed, and why:I added scroll-margin-top: 75px; to section and overflow-x: hidden; to body in custom.css, plus bg-white on <header class="border-bottom sticky-top bg-white">. scroll-margin-top offsets the scroll position by the navbar's height so headings stay visible, and bg-white stops page text from showing behind the navbar.

- How I checked it in the browser, and what I saw:I opened DevTools (F12), switched to a 375px mobile viewport, clicked every link in the collapsed hamburger menu, and scrolled down—confirming that section headings stopped cleanly below the sticky navbar with zero horizontal scrollbar.
