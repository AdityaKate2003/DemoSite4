# LensMoments Photography Website

## Overview

LensMoments is a modern, luxurious photography booking and portfolio website designed to showcase photography work and enable clients to book photography sessions. The website features an elegant black-and-silver aesthetic with smooth animations, responsive design, and interactive elements. Built as a static multi-page website using vanilla HTML, CSS, and JavaScript.

**Current Status:** Production-ready, fully functional website with all 5 pages and interactive features implemented.

## User Preferences

Preferred communication style: Simple, everyday language.

**Design Requirements:**
- Elegant black-and-silver theme (avoiding golden, blue, and orange colors)
- Modern, luxurious aesthetic
- Smooth animations and transitions
- Mobile-friendly responsive layout

## System Architecture

### Frontend Architecture

**Technology Stack:**
- Pure HTML5, CSS3, and vanilla JavaScript (no frameworks)
- Font Awesome 6.4.0 for icons
- Google Fonts (Playfair Display, Poppins) for typography

**Design Pattern:**
- Multi-page application (MPA) structure with 5 core pages
- Custom CSS with CSS variables for theming
- Event-driven JavaScript architecture with modular initialization functions

**Rationale:** The pure vanilla approach was chosen for simplicity, fast load times, and zero build dependencies. This makes the site easily deployable on any static hosting platform without compilation steps.

### Pages Structure

1. **index.html** - Home page with hero banner, slow zoom-in animation, floating "Book Now" button, scrolling testimonials, and about section
2. **portfolio.html** - Filterable gallery showcase with masonry-style layout and lightbox preview
3. **events.html** - Photography packages and pricing with beautiful grid layout and hover effects
4. **book.html** - Booking form with interactive calendar showing availability
5. **contact.html** - Contact information, message form, and embedded Google Maps

### UI/UX Features

**Loading Animation:**
- Camera icon animation on site entry
- Fades out after 2 seconds with smooth transition

**Custom Cursor System:**
- Dual-cursor design (main cursor ring + dot) for enhanced visual feedback
- Smooth animation using requestAnimationFrame for performance
- Interactive hover states on clickable elements
- Disabled on mobile devices for better UX

**Animation System:**
- Hero section with slow zoom-in background animation (parallax effect)
- Scroll-triggered fade-in animations using IntersectionObserver
- Smooth transitions and hover effects throughout
- Glow animation on CTA buttons
- Auto-scrolling testimonials carousel

**Navigation:**
- Sticky navbar with glass-morphism blur effect
- Responsive hamburger menu for mobile devices
- Active page indicators
- Smooth scroll behavior

**Interactive Components:**
- Portfolio filtering system with category-based display (All/Weddings/Portraits/Nature/Fashion)
- Lightbox modal for full-size image viewing with keyboard navigation (arrows, escape)
- Interactive calendar with availability status (Available/Booked/Limited Slots)
- Month navigation on calendar
- Form validation and submission handling
- Success confirmation modals
- Newsletter subscription forms
- Back-to-top button with scroll-based visibility

### Styling Architecture

**CSS Organization:**
- CSS custom properties (variables) for consistent theming
- Black-and-silver luxury color palette:
  - Primary: #0a0a0a (deep black)
  - Secondary: #1a1a1a (charcoal)
  - Accent Silver: #c0c0c0
  - Accent Platinum: #e5e5e5
  - White: #ffffff
- Mobile-first responsive design approach
- Breakpoints at 968px and 640px
- Utility classes for animations and transitions

**Rationale:** CSS variables enable easy theme management and consistent styling across all pages. The black-and-silver scheme creates a premium feel appropriate for a luxury photography business.

### JavaScript Module Structure

**Core Initialization Functions:**
- `initCustomCursor()` - Custom cursor behavior with smooth following animation
- `initNavbar()` - Navigation interactivity, scroll effects, and mobile menu
- `initScrollAnimations()` - Scroll-based fade-in animations using IntersectionObserver
- `initBackToTop()` - Back-to-top button functionality
- `initPortfolio()` - Portfolio filtering logic with smooth show/hide transitions
- `initLightbox()` - Image viewer modal with navigation and keyboard support
- `initBookingForm()` - Booking form validation, date restrictions, and confirmation modal
- `initCalendar()` - Interactive calendar with availability status and month navigation
- `initContactForm()` - Contact form handling with success message
- `initNewsletterForm()` - Newsletter subscription handling

**Rationale:** Modular function structure allows for easy maintenance and selective feature initialization based on the current page. All modules initialize on DOMContentLoaded to ensure proper element availability.

### Performance Optimizations

- RequestAnimationFrame for smooth cursor animations
- IntersectionObserver for efficient scroll animations
- Smooth scrolling enabled via CSS
- Minimal external dependencies (only fonts and Font Awesome icons)
- Lightweight vanilla JavaScript (no heavy frameworks)

## External Dependencies

### CDN Resources

**Google Fonts:**
- Playfair Display (weights: 400, 500, 700) - Serif font for headings
- Poppins (weights: 300, 400, 500, 600) - Sans-serif font for body text

**Font Awesome:**
- Version 6.4.0 via CDN
- Used for icons throughout the site (camera, social media, UI elements)

**Rationale:** Using CDN-hosted resources reduces server load and leverages browser caching. Google Fonts and Font Awesome are industry standards with high availability and performance.

### Forms and Data Handling

**Current State:**
- Forms are fully implemented in HTML with client-side validation
- JavaScript handles form submission with success messages
- No backend integration currently configured (forms display success messages only)

**Future Integration Points:**
- Booking form submissions will require backend API or form service
- Contact form submissions need email delivery service
- Newsletter subscriptions require email marketing platform integration
- Potential integrations: EmailJS, Formspree, SendGrid, Mailchimp

### Google Maps Integration

- Embedded Google Maps iframe on contact page
- Shows studio location in Los Angeles, CA
- Custom map overlay with studio information and "Get Directions" button

## Recent Changes

**October 5, 2025:**
- Created complete LensMoments photography website from scratch
- Implemented all 5 pages with full navigation
- Built elegant black-and-silver theme as per requirements (no blue/orange/gold)
- Added all interactive features: custom cursor, lightbox gallery, booking calendar, form validation
- Configured smooth animations: loading screen, parallax effects, scroll animations, hover effects
- Made fully responsive with mobile breakpoints
- Tested all pages and confirmed proper functionality
- Server running on port 5000 with Python HTTP server

## Project Structure

```
/
├── index.html           # Home page
├── portfolio.html       # Portfolio gallery
├── events.html          # Events & Packages
├── book.html            # Booking form
├── contact.html         # Contact page
├── styles.css           # All CSS styling
├── script.js            # All JavaScript functionality
└── replit.md            # This documentation file
```

## Browser APIs Used

- `requestAnimationFrame` - Smooth cursor animations
- `addEventListener` - Event handling throughout
- `querySelector/querySelectorAll` - DOM manipulation
- `IntersectionObserver` - Scroll-triggered animations
- `FormData` - Form data collection
- Keyboard events - Lightbox navigation support

## Deployment

**Current Setup:**
- Simple Python HTTP server serving static files
- Runs on port 5000
- No build process required

**Ready for Publishing:**
- Website is production-ready and can be deployed to any static hosting
- Consider static hosts: Netlify, Vercel, GitHub Pages, or Replit Deployments
- No server-side processing currently needed (all client-side)
