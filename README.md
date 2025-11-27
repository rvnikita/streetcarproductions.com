# Streetcar Productions Website

Official website for Streetcar Productions - an innovative theater company presenting powerful performances in New York City.

## Structure

```
streetcarproductions.com/
├── index.html                 # Main landing page
├── sitemap.xml               # SEO sitemap
├── robots.txt                # Search engine instructions
├── shows/                    # Show pages
│   └── the-mutt.html        # The Mutt show page
├── actors/                   # Individual actor pages
│   ├── benjamin-nowak.html
│   ├── jaden-cavalleri.html
│   ├── tommy-dougherty.html
│   ├── fabio-bernardis.html
│   ├── marcus-troy.html
│   ├── sasha-litovchenko.html
│   ├── alina-mihailevschi.html
│   └── anoushka-nesterova.html
├── css/                      # Stylesheets
│   └── main.css             # Main stylesheet with reusable components
├── js/                       # JavaScript files
└── images/                   # Image assets

```

## Features

### SEO Optimized
- Semantic HTML5
- Meta tags for social media (Open Graph, Twitter Cards)
- Structured data (Schema.org JSON-LD)
- XML sitemap
- Canonical URLs
- robots.txt

### Responsive Design
- Mobile-first approach
- Flexible grid system
- Responsive typography using clamp()
- Breakpoints for tablet and mobile devices

### Reusable Components
All styling is built with reusable CSS components:
- Header/Navigation
- Hero sections
- Cards
- Grids (2, 3, and 4 column)
- Buttons (primary, secondary, large)
- Quotes/Testimonials
- FAQ items
- Cast/Team member grids
- Footer

### Performance
- Clean, minimal CSS
- No external dependencies
- Optimized for fast loading

## Current Productions

### The Mutt
Based on Dostoevsky's *The Brothers Karamazov*
- Dates: September 10-21, 2025
- Venue: IATI Theater, 64 E 4th St, New York, NY
- Directors: Anoushka Nesterova and Elena Che
- Choreography: Gisela Quinteros

## Adding New Shows

To add a new show:

1. Create a new HTML file in the `shows/` directory
2. Use [the-mutt.html](shows/the-mutt.html) as a template
3. Update the content with show-specific information
4. Add SEO meta tags and structured data
5. Update [index.html](index.html) to feature the new show
6. Add the new page to [sitemap.xml](sitemap.xml)

## Adding New Actors

To add a new actor:

1. Create a new HTML file in the `actors/` directory
2. Use existing actor pages as templates
3. Update with actor-specific information
4. Link from relevant show pages
5. Add to [sitemap.xml](sitemap.xml)

## CSS Variables

The design system uses CSS custom properties for consistency:

```css
/* Colors */
--primary-color: #1a1a1a
--secondary-color: #2d2d2d
--accent-color: #d4af37
--text-primary: #ffffff
--text-secondary: #cccccc

/* Typography */
--font-primary: Georgia, serif
--font-secondary: Helvetica Neue, sans-serif

/* Spacing */
--spacing-xs to --spacing-xl
```

## Browser Support

- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile browsers (iOS Safari, Chrome Mobile)
- Graceful degradation for older browsers

## Contact

For questions or inquiries:
- Email: info@streetcarstudio.com
- Website: http://streetcarproductions.com/

## License

© 2025 Streetcar Productions. All rights reserved.
