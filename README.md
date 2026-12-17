# Fieldnote Supply Co.

A responsive outdoor gear guide for first-time overnight hikers.

I built Fieldnote Supply Co. as my final project for the HTML
and CSS Fundamentals course through VetBoss. It was my first
website built from scratch.

**Status:** Completed  
**Built with:** HTML5 and CSS3

## Why I Built It

Growing up in Scouting and earning my Eagle Scout rank gave me
an appreciation for spending time outdoors.

For my first website, I chose a subject I was familiar with.
I wanted to help someone preparing for their first overnight
hike understand what equipment to bring and why they might
need it.

I organized the guide around four basic equipment categories
and kept the descriptions short enough to read on a phone.

## Website Features

- Full-width introductory section with outdoor photography
- An "Explore the gear" link that takes visitors directly to
  the equipment guide
- Four equipment cards with photographs and practical advice
- Responsive layouts for desktop, tablet and mobile devices
- Descriptive alternative text for equipment images

## Equipment Guide

| Category | Purpose |
| --- | --- |
| Packs | Carrying clothing, food, water and overnight equipment |
| Shelter | Choosing a tent and preparing for an overnight stay |
| Camp Kitchens | Preparing meals and heating water at camp |
| Trail Lighting | Keeping both hands free after dark |

## Technical Implementation

I built the website using HTML and CSS without JavaScript,
external frameworks or build tools.

| Technology | Implementation |
| --- | --- |
| Semantic HTML | Organized the page using header, main, section, article and footer elements |
| CSS Grid | Arranged equipment cards into responsive columns |
| Media queries | Adjusted layouts for different screen widths |
| CSS `clamp()` | Allowed headings to scale with the viewport |
| CSS `minmax()` | Controlled column sizing within the equipment grid |
| Anchor links | Connected the introductory section to the equipment guide |
| Alternative text | Described equipment photographs for screen reader users |

## Responsive Design

I used CSS Grid and two media queries to create three layouts
for the equipment guide.

| Viewport Width | Grid Layout |
| --- | --- |
| Above 60rem | Four columns |
| Above 38rem through 60rem | Two columns |
| 38rem and below | One column |

The equipment cards adjust to the available screen width while
keeping the same reading order across all three layouts.

## What I Learned

Before this project, I had practiced individual HTML and CSS
concepts during class. Building Fieldnote Supply Co. gave me
the opportunity to combine those lessons into a complete
website.

One of the decisions I had to make was how to display four
equipment cards on smaller screens. I used CSS Grid and media
queries to reduce the number of columns as the available
space decreased.

I've since applied those same techniques to my independent
project, [Next Chapter](https://github.com/patgouker/next-chapter).

## Running Locally

Clone the repository and navigate to the project directory.

```bash
git clone https://github.com/patgouker/fieldnote-supply-co.git
cd fieldnote-supply-co
```

Open `index.html` in a web browser.

Alternatively, open the project in Visual Studio Code and
use the Live Server extension.

No package installations or build steps are required.

### Testing the Layout

- Select "Explore the gear" to navigate to the equipment guide.
- Resize the browser window to view all three grid layouts.
- Use Chrome DevTools to inspect the mobile layout.

## Future Improvements

- Compress photographs and evaluate WebP image formats
- Add responsive image selection using `srcset` and `sizes`
- Review keyboard navigation and color contrast
- Measure desktop and mobile performance using Lighthouse

## Author

**Patrick J. Gouker II**

[LinkedIn](https://www.linkedin.com/in/patrick-gouker) |
[GitHub](https://github.com/patgouker)
