v2.3.5

- next.js -> 16.5

v2.3.4

next patch -> 16.4.5

v2.3.3

- chore: update dependencies for Node.js 26

Upgrade Next.js, React, Framer Motion, React Icons, and
react-intersection-observer. Refresh related dependencies and
apply available npm audit fixes.

v2.3.2

### Dependency updates

- Next.js 16.4.1 → 16.4.3 (and eslint-config-next to match)
- React and React DOM 19.3.0 → 19.3.1
- Framer Motion 12.43.0 → 14.9.0
- React Icons 4.12.0 → 5.7.0
- React Intersection Observer 9.5.3 → 11.0.1
- React Hot Toast 2.4.1 → 2.6.1
- PostCSS 8 → 8.5.32
- npm audit fix: resolved the high-severity zod advisory. 16 moderate advisories remain, all dev-only (eslint plugin chain via minimatch).
- Not updated: ESLint 10 (not evaluated) and slick-carousel 2.0.0 (adds a jQuery peer dependency and is not needed, because only its CSS is used).
- Verified on Node 26: build, dev and lint pass.

v2.3.1

- update next.js to 16.4.1

v2.3.0

- updated form to react 18 to 19, removed forced engine node 22x, tailwind 3 to 4
- added changes to make tailwind 4 work

v2.2.2

- updated to next.js 16.4

v2.2.1

- Next.js securuty update

v2.2.0

- infite scrolling implemented

v2.1.1

- buttons in contacts are more tighten when under 390px

v2.1.0

- contact section doesnt provoce a scroll bar in mobile

v2.0.1

- updated gitignore

v2.0.0

- update to next.js 16
  - middleware.js is now proxi.js
- some SEO corrections that already existed

v1.1.0

- audit fixed all possible vulnerabilities
- fixed all ui errors

v1.0.38

- now running with node 22.22.18
- set engine in package.json with 22.x

v 1.0.37

- set canonical also for / page.js

v 1.0.36

- added canonical to / route and /all-events
- corrected the canonnical tipo of /all-avents${id} to " `/all-events${id}`,"
- changed in layout.js : process.env.NEXT_PUBLIC_BASE_URL || 'http://localhost:3000' (now to localohost instead of vercel app)

v 1.0.35

- removed FAX dummy number and UmSt dummy ID in Imprint

v 1.0.34

What's new:

- justify-center for date and time row in evnent modal

Done:

- Major content coming from Storyblok CMS including all images
- internationalization implementent and working testwise with the "about" menu button
- middleware checking the prefered locale
- Custom Google Fonts
- generate Static Params is active

- Header with Navbar
  - Language Buttons in Menu (wo function so far)
  - InView for Sections: Colored Menubuttons regarding the section that is in View
  - Titles directly in Section Components
    - Underline included
- Hero image
  - Blur and Opacity Effect for Hero when scrolling in Desktop version
- About Section
- Event Carousel with modal button for more info
- skeleton appears when loading image for singe event site
  - Motion Effect in View for Events and Programs
  - Icons view button in Events Section
    - --> leads to all-events route.
    - nested dynamic route for single Events
      - in Single Event modal for image on click

- Programs section with carousel
  - media queries for the arrows
- contact section with buttons for privacy and imprint

- SEO
  - robots js
  - static and dynamic sitemap
  - static and dynamic title
  - static and dynamic opengraph
  - static OpenGraph and twitter image in root and all events route.
  - dynamic OpenGraph for event slug
