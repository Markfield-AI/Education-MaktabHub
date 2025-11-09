# Maktab Finder - Design Guidelines

## Design Approach

**System Selected:** Material Design (Adapted)
**Rationale:** Information-dense directory application requiring clear hierarchy, robust filtering UI, and trustworthy presentation for sensitive educational/safeguarding content. Material's elevation system and structured components suit the multi-layered information architecture.

**Reference Inspiration:** Rightmove, Zoopla (location-based search), NHS Find Services (trust/credibility), Indeed (filtering patterns)

## Core Design Principles

1. **Trust First:** Clean, professional layouts that establish credibility
2. **Information Clarity:** Strong typographic hierarchy for dense data
3. **Mobile-First:** Parents searching on-the-go
4. **Progressive Disclosure:** Show essentials first, details on demand

## Typography System

**Font Family:** 
- Primary: 'Inter' (Google Fonts) - for UI and body text
- Accent: 'Poppins' (Google Fonts) - for headings

**Hierarchy:**
- Hero Heading: Poppins Bold, 3xl (mobile) / 5xl (desktop)
- Page Titles: Poppins SemiBold, 2xl / 4xl
- Section Headings: Poppins SemiBold, xl / 2xl
- Card Titles: Inter SemiBold, lg / xl
- Body Text: Inter Regular, base / lg
- Labels/Meta: Inter Medium, sm / base
- Fine Print: Inter Regular, xs / sm

## Layout System

**Spacing Primitives:** Tailwind units of 2, 4, 6, 8, 12, 16
- Tight spacing: 2, 4 (within components)
- Standard spacing: 6, 8 (between elements)
- Section spacing: 12, 16 (major divisions)

**Container Strategy:**
- Max width: 7xl for full-width sections
- Content max: 5xl for readable content
- Compact max: 3xl for forms/focused tasks

**Grid System:**
- Search Results: 1 column (mobile), 2 columns (tablet), 3 columns (desktop)
- Filters: Stacked (mobile), Sidebar (desktop)
- Comparison: Stacked cards (mobile), Side-by-side table (desktop)

## Page-Specific Layouts

### Landing Page (Postcode Search)
- Centered hero with postcode input (60vh height)
- Large, focused search box with autocomplete
- Below fold: Trust indicators (verified count, recent reviews, coverage stats) - 3-column grid
- Featured maktabs carousel
- How It Works section (3-step process)
- Footer with quick links

### Search Results Page
**Desktop Layout:**
- Left sidebar (25% width): Sticky filter panel with collapsible sections
- Main content (75% width): Map toggle + results grid
- Top bar: Sort dropdown, view toggle (grid/list), results count

**Mobile Layout:**
- Bottom sheet for filters (slide-up drawer)
- Toggle between map view and list view
- Floating filter button

### Maktab Detail Page
**Hero Section:**
- Image gallery carousel (if available) or placeholder
- Maktab name, verified badge, rating summary
- Quick actions: Save, Share, Compare

**Content Tabs:**
1. Overview (key info, programs, hours)
2. Safeguarding (policies, DBS, certifications)
3. Learning (curriculum, teacher qualifications, progress tracking)
4. Facilities (accessibility, transport, amenities)
5. Costs (fees, discounts, payment methods)
6. Reviews (ratings breakdown, verified reviews)

**Sticky Sidebar (Desktop):**
- Contact card with distance, CTA button
- Key facts summary
- Similar maktabs

## Component Library

### Navigation
- Top app bar: Logo, search shortcut, saved (heart icon), menu
- Breadcrumbs on detail pages
- Back button for mobile navigation

### Search & Filters
**Search Box:**
- Large input with location icon
- Autocomplete dropdown
- "Use my location" option
- Clear button

**Filter Panel:**
- Collapsible sections with count badges
- Multi-select checkboxes (gender, programs, days)
- Range sliders (distance, age, class size)
- Dropdown selects (madhab, language)
- Radio buttons (sorting options)
- Apply/Clear buttons sticky at bottom

### Cards

**Maktab Card (Results Grid):**
- Image thumbnail (3:2 ratio) or placeholder with icon
- Badge overlay: "Verified Safe", "New", distance pill
- Title (Maktab name)
- Meta row: Gender • Ages • Programs (truncated)
- Rating stars + review count
- Distance + estimated travel time
- Primary CTA: "View Details"
- Secondary action: Heart icon (save)

**Comparison Card:**
- Condensed vertical layout
- Remove button (X in corner)
- Key attributes in table format
- Highlighted differences

**Review Card:**
- 5-star rating display
- Verified badge (if parent enrolled)
- Review text (expandable)
- Helpful voting buttons
- Date and parent initials
- Tags (e.g., "Hifz program", "Great facilities")

### Interactive Map
- Clustered markers for multiple maktabs
- Custom marker icons (green for verified, blue for standard)
- Info card on marker click
- "View Details" button in card
- Zoom controls, center on location button

### Badges & Indicators
- "Verified Safe" badge: Shield icon, trust-green accent
- Program badges: Pill shaped, subtle backgrounds
- Capacity indicators: "Spots Available", "Waitlist", "Full"
- Feature icons: Heroicons for consistency

### Forms
**Enquiry/Contact Form:**
- Grouped fields with labels above
- Input validation with inline error messages
- Dropdown for enquiry type
- Textarea for message
- Checkbox for data consent
- Submit button (full width on mobile)

**Review Submission:**
- Star rating selector (large, tappable)
- Category ratings (Teaching, Facilities, Communication)
- Text input with character count
- Photo upload option
- Anonymous toggle
- Submit button

### Data Display
**Information Sections:**
- Icon + label pattern for key facts
- Definition list for specifications
- Tables for fee breakdowns (responsive, stacks on mobile)
- Expandable accordions for lengthy policies

**Stats/Metrics:**
- Large numbers with supporting text
- Progress bars for satisfaction percentages
- Comparison charts (simple bar charts)

### Actions & CTAs
**Primary CTA:** 
- Elevated button, full corners
- "Enquire Now", "Contact Maktab", "Apply"
- Full width on mobile, fixed width on desktop

**Secondary CTA:**
- Outlined button
- "Book Visit", "Save for Later"

**Icon Buttons:**
- Save/Favorite (heart)
- Share (share icon)
- Compare (checkbox or plus)

## Responsive Behavior

**Breakpoints:**
- Mobile: < 640px (base styles)
- Tablet: 640px - 1024px
- Desktop: > 1024px

**Key Adaptations:**
- Navigation: Hamburger menu (mobile) → Full nav (desktop)
- Filters: Bottom sheet (mobile) → Sidebar (desktop)
- Cards: Full width stack (mobile) → Grid (desktop)
- Tables: Vertical stack (mobile) → Horizontal (tablet+)
- Map: Full viewport toggle (mobile) → Split view (desktop)

## Accessibility Standards

- WCAG AA compliance minimum
- Keyboard navigation for all interactive elements
- Focus indicators (2px outline offset)
- ARIA labels for icon buttons
- Alt text for all images
- Semantic HTML structure
- Skip links for main content
- Color contrast ratios maintained
- Form labels always visible (not placeholder-only)

## Images

**Hero Section (Landing):** 
Large, welcoming image showing diverse children in learning environment (mosque/maktab setting). Overlaid with semi-transparent gradient for text readability.

**Maktab Cards:** 
3:2 aspect ratio thumbnails of facilities/classrooms. If unavailable, use illustrated placeholders with maktab initials and subtle pattern.

**Detail Page Gallery:** 
Carousel of 4-6 images showing: exterior, classroom, facilities, activities. Lightbox on click.

**Trust Indicators:** 
Icon-based illustrations (not photos) for verification badges, safety symbols.

## Animations

Use sparingly, only for:
- Filter panel slide-in (mobile)
- Card hover lift (subtle elevation change)
- Loading spinners
- Success confirmations (checkmark)
- Map marker clustering animation

No: Scroll animations, parallax, excessive transitions