# Book Your Glow — Design Rationale

## 1. Project overview

Book Your Glow is a mobile-responsive website concept for a salon / beauty studio in Durban, KwaZulu-Natal. The design focuses on helping prospective clients understand the service offering, compare starting prices and estimated appointment times, and submit an appointment enquiry without needing to phone or message the salon first.

The visual direction is warm, calm and contemporary. A cream background, dusty-rose accents, espresso typography and editorial photography create a welcoming beauty-studio identity without making the interface feel overly decorative.

> Portfolio note: Book Your Glow is a fictional concept. The service menu, prices and durations are illustrative. They must be confirmed by a real business before publication.

## 2. Design objective

The primary objective is to turn a website visit into a qualified appointment enquiry. The experience should answer four questions quickly:

1. What does the salon offer?
2. Which service may suit my needs?
3. What is the approximate price and time commitment?
4. How do I ask for an appointment?

The main conversion action is **Book an appointment / Make an enquiry**. Secondary actions help visitors explore the service menu or ask a question before committing.

## 3. Target audience and user needs

The intended audience is people in Durban who are exploring hair-care and styling services and want a convenient way to understand options before contacting a salon.

Likely user needs include:

- Clear service descriptions rather than vague category labels.
- Up-front starting prices and approximate durations.
- A quick way to request a preferred date and time.
- Reassurance that an enquiry is not the same as a confirmed booking.
- A layout that works comfortably on a phone.

## 4. Information architecture and user flow

**Primary navigation:** Home → Services → Contact / Enquiry.

**Typical journey:**

1. A visitor lands on the homepage and sees the salon positioning and primary call to action.
2. They review featured services or open the full service menu.
3. They compare descriptions, starting prices and estimated durations.
4. They select **Enquire** for a service, which carries that service into the contact form.
5. They enter contact details, a preferred date and optional timing or notes.
6. The prototype validates the required fields and displays a demo confirmation state.
7. In a live implementation, the salon would receive the enquiry and confirm availability directly with the client.

The flow avoids requiring account creation before a visitor can ask about an appointment. This reduces friction for first-time visitors.

## 5. Page-level UX and conversion decisions

### Homepage

- **Clear value proposition:** “Your glow. Your time.” communicates a personal, convenient salon experience in a short headline.
- **Location context:** Durban is stated near the top so visitors can quickly judge relevance.
- **Primary CTA:** “Find your appointment” is prominent in the hero section and repeated lower on the page.
- **Secondary CTA:** “Explore our services” supports visitors who need more information before enquiring.
- **Trust cues:** Care-led service, clear pricing and easy enquiries explain what the visitor can expect without inventing customer reviews or unsupported business claims.
- **Service previews:** Three featured service cards make the offer scannable and link directly to a preselected enquiry form.
- **Booking explanation:** A three-step summary makes the next action feel simple and predictable.

### Services page

- **Comparable information:** Every service includes a name, short description, estimated duration and starting price.
- **Scannable structure:** A numbered list makes it easier to compare services without opening separate pages.
- **Contextual CTA:** Each service has its own enquiry link. The selected service is passed into the contact form to reduce repeated typing.
- **Price transparency:** A note explains that the prices are illustrative and may vary after consultation. This avoids presenting demo values as verified quotations.

### Contact / lead-generation page

- **Focused form:** The form asks only for information needed to follow up: name, email, service, preferred date, and optional phone, time and message.
- **Useful defaults:** “Any time” is available for people who are flexible.
- **Inline validation:** Errors appear next to the relevant fields and explain how to correct them.
- **Date protection:** Past dates are blocked in the browser.
- **Consent:** A required consent checkbox explains that details are used to respond to the enquiry.
- **No false confirmation:** The page clearly says that the preferred time is a request, not a confirmed booking. The demo success state also explains that no message is transmitted by this prototype.

## 6. Visual design system

| Element | Choice | Purpose |
|---|---|---|
| Primary background | Warm cream `#F8F4EF` | Soft, welcoming canvas |
| Surface | Off-white `#FFFDF9` | Separates cards and form areas |
| Primary text | Espresso `#2C211D` | Strong readable contrast |
| Accent | Dusty rose `#D9A6A0` | Adds warmth and brand personality |
| Accent text | Deep rose `#A96562` | Stronger emphasis for links and labels |
| Supporting surface | Sand `#E8D9C6` | Creates calm section contrast |
| Display type | Playfair Display | Editorial, elegant headings |
| Body type | DM Sans | Clear, modern interface text |
| Shape language | Rounded cards and pill buttons | Friendly, approachable interaction style |

The same palette, typography, button shapes, card treatments and spacing rules are reused across all pages to create a coherent experience.

## 7. Usability and accessibility

- The layout is responsive and mobile-first, with a collapsible mobile navigation.
- Navigation and form controls are keyboard accessible.
- A skip link helps keyboard and assistive-technology users bypass repeated navigation.
- Form inputs have visible labels and clear focus states.
- Validation messages use plain language and are not communicated by colour alone.
- The interface includes a reduced-motion preference.
- Buttons use descriptive action labels rather than generic “Click here” text.
- Text is kept concise and grouped into short sections for scanning.

The design uses a consistent header and footer so visitors can orient themselves and move between pages easily.

## 8. Real-world business considerations

A production salon website would need additional operational support:

- **Live availability:** connect a booking calendar or salon management system so requested times can be checked against stylist schedules and service duration.
- **Enquiry handling:** send form submissions to a secure backend, CRM or approved form provider.
- **Confirmation:** send an email or WhatsApp response once the salon has checked availability.
- **Privacy:** publish a privacy notice, define data retention and protect personal information.
- **Business accuracy:** confirm prices, service descriptions, opening hours, address and contact details.
- **Policies:** add deposits, cancellation terms, late-arrival rules and rescheduling instructions if the salon uses them.
- **Accessibility testing:** test with keyboard navigation, screen readers, zoom and real mobile devices.

## 9. Prototype scope and limitations

Included in this build:

- Three responsive pages: Home, Services and Contact.
- Mobile navigation.
- Service-specific enquiry links and form preselection.
- Client-side form validation and demo success feedback.
- Editable SVG mockups for desktop and mobile layouts.
- Design tokens and GitHub-ready documentation.

Not included:

- Live appointment inventory or stylist calendars.
- Backend form delivery, database storage or email notifications.
- Payment processing, deposits or account registration.
- Verified business address, phone number, opening hours or customer testimonials.

These omissions are intentional because the concept does not represent a verified operating salon.

## 10. Next iteration

1. Confirm the real business profile, service menu and prices.
2. Connect the enquiry form to a secure service and test delivery.
3. Add live availability and a proper appointment confirmation flow.
4. Add stylist selection if the salon has multiple stylists.
5. Add real photography and verified customer testimonials with permission.
6. Test the design with representative users and refine the form based on completion rates.

## 11. Success measures

A future live version could be evaluated using:

- Homepage-to-service-page click-through rate.
- Service-page-to-enquiry click-through rate.
- Enquiry form completion rate and abandonment rate.
- Percentage of enquiries that become confirmed appointments.
- Mobile form completion rate.
- Number of enquiries requiring follow-up because key information was missing.

The design is successful when visitors can understand the salon’s offer, make an informed service choice and submit a clear appointment request with minimal effort.
