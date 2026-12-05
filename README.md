# 🍽️ Food Project

A responsive, single-page food-delivery website concept built with **HTML and CSS**. It presents a restaurant/meal service through a promotional landing page with meal photography, a step-by-step ordering explanation, city information, testimonials, subscription plans, and a contact form.

> **Project status:** This is a front-end showcase/prototype. The repository does not include a server, database, authentication, payment processing, live restaurant data, or order-submission functionality.

## ✨ What the website includes

- 🏠 **Hero and navigation:** A full-screen photographic introduction, brand logo, anchor links to page sections, and calls to action.
- 🥗 **Service highlights:** Four feature cards with icons and introductory copy.
- 🍕 **Meal gallery:** Eight food images arranged in a two-row showcase.
- 📱 **How it works:** Three ordering steps, a phone graphic, and app-store-style badges.
- 🌍 **City cards:** Four location profiles with images, customer/chef counts, and social handles.
- 💬 **Testimonials:** Three customer quote cards over a background image.
- 💳 **Plans:** Premium, Pro, and Starter pricing cards with feature lists and sign-up buttons.
- ✉️ **Contact form:** Name, email, referral source, newsletter checkbox, message field, and submit control.
- 🔗 **Footer:** About/app navigation, social iconography, and copyright text.

## 🧰 Technologies and dependencies

| Technology | How it is used |
| --- | --- |
| HTML5 | Page structure, semantic sections, links, images, lists, and form controls. |
| CSS3 | Layout, colors, typography, backgrounds, responsive breakpoints, and hover effects. |
| jQuery | Handles smooth scrolling for in-page anchor links in `vendors/js/scroll.js`. |
| AOS (Animate On Scroll) | Adds scroll-triggered entrance/zoom effects through `data-aos` attributes and `AOS.init()`. |
| Ionicons | Supplies feature, location, plan, and social icons. |
| Google Fonts | Loads the Righteous typeface. |
| Normalize.css | Reduces browser-default styling differences. |
| Float-based grid stylesheet | Provides reusable column classes such as `span_1_of_3` and `span_1_of_4`. |

Third-party scripts, icons, and fonts are loaded from external CDNs, so those resources depend on network availability. There is no package manager or build step configured.

## 🗂️ Repository structure

```text
.
├── index.html                 # Single-page website markup and external script setup
├── resources/
│   ├── css/
│   │   ├── style.css          # Main visual styles and desktop layout
│   │   └── queries.css        # Responsive rules at tablet/mobile widths
│   └── img/                   # Logo, hero, meal, city, customer, and app images
└── vendors/
    ├── css/
    │   ├── grid.css           # Float-based column grid
    │   └── normalize.css      # Cross-browser baseline styles
    └── js/
        └── scroll.js          # jQuery-powered smooth anchor scrolling
```

## 🧠 Concepts used in the code

### 🧱 HTML structure and navigation

`index.html` uses a document structure with a language declaration, character encoding, and viewport metadata. Content is grouped into `header`, `nav`, `section`, and `footer` elements. Section IDs (`feature`, `hiw`, `city`, `plans`, and `signup`) connect navigation and call-to-action links to locations on the same page. Headings, paragraphs, lists, figures, blockquotes, and `cite` elements organize the content.

The contact area demonstrates native HTML form controls and browser validation: the name and email fields are marked `required`, and `type="email"` checks that an email address has a suitable format. At present, `action="#"` does not send the form to a real service.

### 🎨 CSS cascade, selectors, and box model

`resources/css/style.css` establishes shared defaults with the universal selector (`*`) and `box-sizing: border-box`, then styles elements and reusable classes. Class names such as `.row`, `.box`, `.btn`, `.plan-box`, and `.icon-small` keep styles reusable across sections. Pseudo-classes such as `:hover`, `:active`, `:link`, and `:visited` provide interactive link/button states; pseudo-elements such as `h2:after` create decorative heading underlines without extra markup.

The design uses spacing, borders, rounded corners, opacity, transforms, and transitions to distinguish content and add visual feedback. A dark linear-gradient is layered over hero/testimonial photos to improve contrast with foreground text.

### 📐 Layout and responsive design

The layout combines a centered, maximum-width `.row`, a vendor float-based percentage grid, floats, and some modern CSS features including `aspect-ratio`, `object-fit`, and `display: flow-root`. The image gallery uses four equal-width items per row. `resources/css/queries.css` applies media queries at **1200px**, **1023px**, **767px**, and **480px** to adjust padding, typography, columns, and form widths for smaller viewports.

### 🖼️ Images and visual presentation

Images are stored locally in `resources/img/` and referenced with relative paths. CSS uses `background-size: cover` and `background-position: center` for large photographic backgrounds, while `object-fit: cover` keeps gallery photos within consistent frames. The gallery applies an opacity/scale treatment and changes it on hover.

### 🎞️ Animation and interaction

AOS animation attributes (`data-aos`, `data-aos-duration`) are attached to selected sections and images; the library is initialized at the end of the document. `vendors/js/scroll.js` waits for the document to be ready, listens for clicks on anchors with a fragment, animates the page to the matching element, and updates the URL fragment after scrolling.

### 📦 Vendor styles

`vendors/css/normalize.css` provides a cross-browser baseline. `vendors/css/grid.css` defines percentage-width columns and float clearing patterns for grids of different sizes. These files are dependencies used by the page rather than application-specific business logic.

## ▶️ Run locally

No build tools are required. Clone or download the repository and open `index.html` in a browser. For a more representative local experience, serve the repository directory with any static web server; external CDN assets still require an internet connection.

## 🔎 Code review notes

This is a static review of the repository files; it does not claim that every viewport, browser, or external CDN was runtime-tested.

- ✅ The project has a clear one-page structure, local asset organization, reusable visual classes, and a reasonable starting set of responsive breakpoints.
- 📝 Much of the page copy is placeholder text, and some visible wording, spelling, and location names should be edited for a finished portfolio or production site.
- 📱 The mobile breakpoint hides `.main-nav` without providing a replacement menu, so mobile users lose the main section navigation.
- 🧭 In `queries.css`, the selector `.app-screen` does not match the image class `.appscreen` in `index.html` and `style.css`; that responsive width rule will not affect the phone image as written.
- 🎯 The hero text uses `top: 50%` with `transform: translate(-50%, 50%)`. A conventional centered positioning pattern uses `translate(-50%, -50%)`; inspect and adjust the current vertical placement in the browser.
- ♿ Several image `alt` values are generic (for example, `food-image` or `customer1`), and social icons are not links. Improve descriptive text alternatives and make social controls keyboard-accessible links with accessible names.
- 🏷️ Some form label `for` values do not match the associated control IDs (including the message, newsletter, and final submit rows), which can impair label activation and assistive-technology use.
- 📬 The contact form has no working submission endpoint, and the plan/app links use placeholder `#` destinations. They currently demonstrate appearance, not completed functionality.
- 🧹 There are stale or unclear details in the markup and styles (including a jQuery comment, an unused `#`-style target, inconsistent class naming, and repeated CSS selectors). Clean these up during a code-quality pass.
- 🚀 External CDN dependencies should be documented and reviewed for version pinning, availability, and integrity/security practices before production deployment.

## 🚀 Future improvements

### 🔥 High priority

1. **Finish the content:** Replace placeholder copy and verify prices, plan descriptions, city details, customer quotes, spelling, and social handles.
2. **Make every action real:** Connect the contact form to a backend or trusted form service, provide success/error feedback, and replace placeholder links with real destinations. Do not collect payment details without a secure payment provider and server-side handling.
3. **Improve mobile navigation:** Add a visible, keyboard-operable mobile menu or keep a compact navigation available at small widths.
4. **Fix responsive and layout issues:** Align `.app-screen`/`.appscreen`, adjust and test hero positioning, and review the page at common phone, tablet, and desktop sizes.
5. **Improve accessibility:** Use meaningful image alternatives, associate every form label with its control, provide accessible names for icon-only links, maintain visible keyboard focus, check color contrast, and respect reduced-motion preferences.

### 🌱 Next steps

- 🧭 Replace the legacy float grid with CSS Grid or Flexbox where practical, and remove unused vendor grid rules.
- ⚡ Optimize images (modern formats, appropriately sized sources, compression, and lazy loading for below-the-fold content) and reduce unnecessary third-party requests.
- 🎨 Refine CSS organization using design tokens/custom properties for colors, spacing, and typography; remove duplicate or obsolete declarations.
- 🧪 Add basic validation/testing: HTML and CSS validation, accessibility checks, and responsive/browser checks.
- 🔐 Review third-party script/style loading and apply a clear dependency/version strategy before production.
- 🛒 If the project is intended to become a real food-ordering product, add a backend/API, restaurant and menu data, cart/checkout flows, order status, authentication where needed, and secure payment integration.

## 📄 License and assets

No license or image-attribution information is specified in the repository. Confirm that you have permission to use and redistribute all bundled images, fonts, and other assets, and add license/attribution details before publishing.
