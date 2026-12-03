# WanderWise – Travel Agency Website

**Course:** Web Dev I – Lab Assignment 5 (Capstone)
**Theme:** Travel Agency Website
**Built with:** HTML5 and CSS3 only (Flexbox + Grid)

## Description
WanderWise is a one-page, responsive website for a travel agency that sells tour packages across India.

## Sections implemented
- **Header / Nav:** logo, brand name, internal links, "Skip to main content" link
- **Hero banner:** title, tagline, call-to-action button, slide-in animation
- **Tour packages:** 4 cards in a CSS Grid (image, facts list, price)
- **Itinerary:** day-by-day accordion using `<details>` and `<summary>`
- **Why us:** list with an `<aside>` of quick facts
- **Reviews:** 3 traveller review cards
- **Inquiry form:** labels, placeholders, `required` fields, dropdown
- **Footer:** contact links, SVG social icons, copyright

## Layout techniques
- Flexbox: header, nav, footer, "Why us" split
- CSS Grid: package cards, reviews, form
- CSS variables in `:root`, relative units (`rem`, `%`, `vh`)
- Hover effects, `transition: all 0.25s ease`, one `@keyframes` animation

## Breakpoints
| Screen | Width | Layout |
|---|---|---|
| Desktop | 1025px and above | 4-column cards |
| Laptop/Tablet | up to 1024px | 2-column cards |
| Tablet | up to 768px | single column, stacked header |
| Phone | up to 480px | smaller text, full-width buttons |

## How to open
1. Download or clone this repository.
2. Double-click `index.html` to open it in your browser.
3. Optional GitHub Pages link: _add your link here_

## Folder structure
```
index.html
style.css
images/        (SVG illustrations and logo)
README.md
```
