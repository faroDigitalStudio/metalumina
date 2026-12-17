# Metalumina

**A light in the dark.**

Based in Harlingen, Texas, we photograph people, events, products and places across the Rio Grande Valley and beyond. Visitors can browse a specialty portfolio, plan a commission or send an inquiry.

**Website:** [metalumina.studio](https://metalumina.studio/)

## Features

- A photographic hero with SVG highlights aligned to the prism’s edges and reflected light
- Three linked portfolios for [Eros](https://erosphotos.com/) (weddings and events), [Nyx](https://nyxpics.com/) (boudoir and editorial) and [Gaia](https://gaiapics.com/) (nature and wildlife)
- Angled photo panels with keyboard focus, pointer interaction and a stacked mobile layout
- An interactive framing study with six service examples and 24 individually positioned crops
- An editable shoot brief with optional format selections and local model requests
- A shared form for bookings, model introductions and general inquiries, plus [direct email](mailto:book@metalumina.studio)
- Responsive WebP imagery, reduced-motion support, local search and social metadata, and structured service listings

## Built With

- HTML, CSS, JavaScript and SVG
- Bootstrap 5 and Bootstrap Icons, adapted from the [BootstrapMade Strada](https://bootstrapmade.com/strada-bootstrap-agency-template/) template
- Formspark for submissions and Google Analytics 4 for measurement

## Framing Study

Choose a service to change the example image. Hover over or focus a format to preview it, then select any combination of website (16:9), social (9:16), square (1:1) and print (4:5). The square format is labeled **Catalog** for commercial shoots.

| Service | Example image | File |
| --- | --- | --- |
| Commercial | Glass fragrance bottle | `study.webp` |
| Portraits | Editorial portrait | `portrait.webp` |
| Real estate | House and courtyard pool | `property.webp` |
| Events | Live music performance | `event.webp` |
| Aerial | Boat in a tidal creek | `aerial.webp` |
| Editing | Color-graded car at dusk | `editing.webp` |

These examples are generated studies for demonstrating composition. The portfolio panels use the existing brand photography.

**Add to inquiry** attaches the selected service, formats and optional model request as a separate `projectBrief` field. Editing or removing the brief preserves the visitor’s message. Selecting a different service or inquiry type clears an incompatible brief.

## Inquiries and Analytics

The form posts to Formspark and includes a native submission path without JavaScript. With JavaScript enabled, failed submissions retain the draft and pending requests temporarily lock the form. Manage notification recipients in Formspark.

| GA4 event | What it measures |
| --- | --- |
| `studio_cta`, `portfolio_click` | Navigation and portfolio destination by link placement |
| `service_select`, `format_select` | Service and format selections in the framing study |
| `brief_attach`, `brief_remove` | Adding, updating or explicitly removing a brief |
| `inquiry_view`, `inquiry_start` | First view of the form options and first form interaction |
| `inquiry_error` | Failed or unconfirmed submission |
| `generate_lead` | Accepted booking or general inquiry |
| `model_intro` | Accepted model introduction, tracked separately from client leads |
| `email_click`, `social_click` | Direct email and social links |

Use `generate_lead` as the client inquiry key event. For bookings alone, filter `inquiry_type` to `Book a project`. Useful event-scoped dimensions include `service_type`, `entry_point`, `has_brief`, `model_request`, `brand` and `placement`. Custom events exclude contact information, free text, reference links and the full brief.

## Maintenance

The site runs on static hosting with no build step. Edit `index.html`, `assets/css/main.css` and `assets/js/main.js` directly.

- Keep study images at 3:2. The `shots` entries in `main.js` set the left and top percentages and caption for each crop. Check all four formats after replacing an image.
- When Hest is ready, add a fourth `.portfolio-pane` with its image, icon, destination and `data-lens="hest"`. Add the corresponding footer link, brand metadata and service label. The layout already accommodates four portfolios.
- Keep the existing `#spectrum` anchor and analytics placement value for continuity with older links and reports.
- Keep the original hero and logo PNGs for social previews and structured data. The hero overlay uses coordinates tied to the current prism image.
