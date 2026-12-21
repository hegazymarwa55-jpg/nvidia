NVIDIA Homepage Clone
A dark-themed rebuild of the NVIDIA homepage in plain HTML, CSS and Bootstrap 5.
Live demo (https://hegazymarwa55-jpg.github.io/nvidia/)
About
This is a front-end practice project: a single-page reproduction of NVIDIA's homepage style, with a black background, the signature green (#76b900), a hero carousel, product and technology cards, and a glowing footer.
It is written as plain HTML and CSS, with Bootstrap 5 handling the layout and the interactive parts. There is no build step, no framework and no custom JavaScript file: the carousel, the dropdown, the mobile menu and the collapsible panels all run on Bootstrap's data attributes.
Built by Marwa Hegazy (https://github.com/hegazymarwa55-jpg).
Educational project, not affiliated with NVIDIA. Product names, copy and images belong to NVIDIA.
What is on the page
Sticky navigation bar — logo, News, Drivers, support, Shop, and a "Games&Tech" dropdown with Laptops, Desktop PCs and RTX AI PCs. It stays at the top while scrolling and collapses into a hamburger menu on small screens.
Hero carousel — auto-playing Bootstrap carousel with prev/next arrows. Each slide pairs a headline, a short paragraph, a call-to-action button and a product image ("RTX. It's On." and "Frames Win Games").
Products — three cards: RTX 50 Series Graphics Cards and Desktops, RTX 50 Series Laptops, and GeForce NOW. Each has a category label, a title, a paragraph and an image.
RTX Technologies — three more cards: DLSS 5, Reflex 2, and RTX. It's On.
Quick links — three buttons (Products, Community & News, Support) that expand and collapse text panels.
Footer — the NVIDIA wordmark, a project tagline, the author's name with an animated glow, and Facebook, LinkedIn and Instagram icons.
Features
Responsive layout built on the Bootstrap grid: cards go from one column on phones to three on desktop (col-12 col-md-4), and the hero splits into text and image at the md breakpoint (col-md-6).
Sticky header (position: sticky plus a z-index) so the navbar stays above the page while scrolling.
Navbar collapse on mobile and a dropdown menu, both driven by data-bs-toggle attributes.
Auto-playing carousel with manual prev/next controls.
Card hover effect: the card lifts 10px and its image zooms to 1.05 inside a container with overflow: hidden, so the image stays clipped.
Custom green button that darkens and switches its text to white on hover, with a 0.3s transition.
Collapsible text panels using Bootstrap's collapse component.
Animated footer name driven by a @keyframes glow loop (2.5s, infinite).
One dark palette throughout: black background, NVIDIA green #76b900 (hover #5d9100).
Tech stack
Layer	What it uses
Markup	HTML5, one page (index.html)
Styles	CSS3 in a single style.css, plus Bootstrap 5.3.8 CSS from jsDelivr (loaded with integrity hashes)
Behaviour	Bootstrap 5.3.8 JS bundle (carousel, collapse, dropdown). No custom JavaScript.
Icons	Font Awesome 6 from cdnjs, brand icons in the footer
Build	None. No npm, no bundler, no preprocessor.
There are no custom media queries: the breakpoints come entirely from Bootstrap's grid and navbar classes.
Run it locally
git clone https://github.com/hegazymarwa55-jpg/nvidia.git
cd nvidia
Then open index.html in a browser, or serve the folder:
python3 -m http.server 8000
and visit http://localhost:8000. An internet connection is needed because Bootstrap and Font Awesome load from CDNs.
Project structure
nvidia/
├── index.html        the whole page
├── style.css         custom styles on top of Bootstrap
└── logo.jpg, photon1.jpg, photon2.jpg, photon3.jpg,
    pron1.jpg … pron6.jpg                      images used by the page (repo root)
What I learned
Laying out a responsive page with the Bootstrap grid and its breakpoint classes instead of writing my own media queries.
Using Bootstrap components through data attributes (data-bs-toggle, data-bs-ride) instead of writing my own JavaScript.
Micro-interactions in CSS: transition and transform for the hover lift and image zoom, and object-fit to keep images inside their box.
A @keyframes animation for the glowing name in the footer.
Reproducing a real site's look by matching its spacing, font weights and single accent colour.
