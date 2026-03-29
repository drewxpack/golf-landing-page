# Silver Creek Golf Club Landing Page ⛳

This is a project I built during my Codecademy Bootcamp. It is a styled landing page for a fictional golf club called **Silver Creek Golf Club**, and the main goal was to practice building a full page with HTML and CSS while keeping it responsive across different screen sizes.

## What this project includes

- A hero section with a background image and call to action button
- An about section
- Featured course views section with hover effects on the cards
- A visit section with club details and hours
- A footer with contact info
- Responsive styling for desktop, tablet, and mobile 📱

## What I practiced

- Writing semantic HTML
- Styling layouts with CSS
- Using Flexbox
- Creating hover effects
- Working with media queries for responsive design
- Organizing a small project folder in a clean way

## Why I used some of this CSS

I wanted this README to also be a quick study guide for me, so here are a few CSS choices I made and why:

- `box-sizing: border-box;`
  This helps sizing feel way more predictable because padding and borders stay inside the total width/height instead of making things randomly bigger.

- `.container { max-width: 1200px; margin: 0 auto; }`
  I used this so the content does not stretch too wide on large screens and stays centered. It makes the page look cleaner and easier to read.

- `display: flex;`
  I used Flexbox in sections like the nav, about section, visit section, footer, and card area because it makes lining things up much easier, especially when switching layouts for tablet and mobile.

- `flex: 1 1 48%;`
  This is a Flexbox shorthand. After researching it means the card can grow, shrink and it starts at about `48%` width. I used 48% so that on tablets two cards could sit next to each other nicely without feeling too cramped.

- `position: sticky; top: 0;`
  I used this on the header so the navigation stays visible while scrolling on desktop. It just makes the page feel more polished and easier to use.

- `min-height: 85vh;`
  I used `vh` here because it is based on the height of the screen, not a fixed pixel size. That helped the hero section feel tall and full on different devices without me having to guess one exact height to work on multiple different screen sizes.

- `object-fit: cover;`
  I used this on images so they keep filling their containers nicely without looking stretched.

- `transition` and `transform`
  These are what make the course cards lift up on hover. Took a bit of resources but I used them to make the page feel a little more interactive on a desktop view.

- `@media` queries
  These were a big part of the project. I used them to change layouts for tablet and mobile so nothing overlaps and the page still looks clean on smaller screens.

## Project files

- `index.html` - the structure of the landing page
- `style.css` - all the styling and responsive design rules
- `.png` files - images used throughout the page
- `styled-landing-page-rubric.md` - the project rubric I used as a guide

## How to run it

This project is just HTML and CSS, so there is no setup needed.

1. Open `index.html` in your browser
2. Resize the browser window if you want to test the responsive layout

## A few notes

This is still a beginner project, so I know there is always room to improve. I mainly focused on making the layout clean, readable, and responsive. I also wanted it to feel calm and a little polished, so I used earthy colors, scenic golf images, and simple hover effects 🌲

## Why I made it

I made this project to get more comfortable building a full landing page from scratch instead of only doing smaller coding exercises. It helped me practice combining structure, styling, spacing, images, and responsive design all in one place.

## Author

Built by Drew -- Codecademy Bootcamp ✨
