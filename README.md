# Book Your Glow — Future Interns UI/UX Task 1

A responsive, conversion-focused website concept for a salon / beauty studio in Durban, South Africa.

## Project deliverables

- `index.html` — homepage with a clear value proposition, featured services and primary booking calls to action.
- `services.html` — service menu with descriptions, illustrative prices, estimated durations and enquiry links.
- `contact.html` — contact / lead-generation page with a validated appointment enquiry form.
- `styles.css` — responsive design system and page styling.
- `script.js` — mobile navigation, service preselection, date validation and front-end form feedback.
- `figma-ready/` — six editable SVG screen mockups (desktop and mobile for each page) plus design tokens.
- `docs/design-rationale.md` — UX flow, usability decisions and conversion rationale.
- `docs/figma-import-guide.md` — instructions for importing the mockups into Figma.
- `docs/portfolio-case-study.pdf` — formatted portfolio presentation.

## Run locally

No build tools or dependencies are required.

1. Download and unzip the project.
2. Open `index.html` in a modern browser.
3. Use the navigation to explore Home, Services and Contact.
4. On the Contact page, submit the form to see client-side validation and the demo success state.

For a local development server, run this from the project folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Interactive behaviour

- Responsive mobile navigation with an accessible expanded/collapsed state.
- Service enquiry links pass the selected service into the contact form.
- The preferred date field blocks past dates.
- Required fields are validated with inline messages.
- A successful demo submission displays a clear confirmation message.

**Important:** this is a front-end prototype. The form does not send, store or email submissions, and it does not check live appointment availability. Connect a backend or form provider before using it for a real salon.

## Content assumptions to confirm before launch

This is a fictional portfolio concept, not a verified operating salon. The location is intentionally broad (`Durban, KwaZulu-Natal`). Service names, prices and durations are illustrative sample content and should be confirmed by the business. Add the real salon address, contact channels, business hours, stylist details, cancellation policy and payment terms before launch.

## Suggested GitHub repository name

`FUTURE_UX_01`

The Future Interns brief specifies a public GitHub repository using the `FUTURE_UX_TaskNumber` pattern for the UI/UX Design track. Add screenshots, the rationale and the project source to the repository. Submit through the official task portal when it is made available.

## Accessibility and responsive notes

- Semantic page landmarks and a skip-to-content link.
- Keyboard-visible focus styles for form controls.
- Labels are programmatically associated with inputs.
- Required form fields use text feedback, not colour alone.
- Reduced-motion preference is respected.
- Layout adapts for desktop, tablet and mobile breakpoints.

## Asset credits

The main salon photograph is an AI-generated visual created for this portfolio concept. It is stored locally at `assets/salon-hero.jpg`.

## Design previews

Preview images are in `docs/previews/`. The editable SVG source files are in `figma-ready/`.

- `01-homepage-desktop.png` / `04-homepage-mobile.png`
- `02-services-desktop.png` / `05-services-mobile.png`
- `03-contact-desktop.png` / `06-contact-mobile.png`
