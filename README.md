<!--
This file provides context/instruction for your repository! They are written in Markdown (.md), for simple formatting:
https://www.markdownguide.org/cheat-sheet/
-->

# Project 3: *Binding*

Demo/template for our [third projects](https://typography-interaction-2627.github.io/project/3/).

> **Students will now create a “book,” assembling a collection of texts from their previous work into a cohesive whole—responding via their curation/selections, in writing, and with their design itself.**
>
> The goal of this project is to apply the skills you have now developed across *multiple* web pages—creating your first *website*. This “book” will include a homepage (its cover), navigation (table of contents), individual pages for each text (chapters), and your introduction (a colophon). It will house your texts and allow a reader to move between them all. The final website will be responsive for screen ~~and print~~ layouts across all its pages.

## About the readings

All three readings ask what happens when a typographic experiment becomes a habit.

- **This is Auto-Tune Typography** (Silvia Sfligiotti, 2020) asks designers to stay aware of the origin and meaning of the typographic formulae they reuse.
- **Typography as Discourse** (Katherine McCoy with David Frej, 1988) follows how type became something to be read, discussed, and interpreted.
- **The Global Style** (Mr. Keedy) argues that modernism never really went away. It was upgraded into a flat, easy, nearly invisible style for cultural institutions.

## Our design

### Readings as windows

Each reading opens in a window with a navigation bar. The red, yellow, and green buttons in the bar link to the three readings, and the current reading is circled. We wanted the readings to feel like files you open from a desktop, each dressed in the look of its own era of interface design.

On the landing page, the three readings are folders. Hovering over a folder previews the title and author of that reading inside the window.

### One color and one voice for each reading

Each reading has its own point color and its own title design.

| Reading | Color | Title and emphasis |
| --- | --- | --- |
| 1. Auto-Tune Typography | Red | Centered title between rules, red highlight, italic pull quotes |
| 2. Typography as Discourse | Brown | Thick bar on the left, underlined *Discourse*, uppercase author line |
| 3. The Global Style | Green | Double rules around the title, black highlight, newspaper-style emphasis |

### Emphasis

We used `<mark>`, `<strong>`, and `<blockquote>` to bring out the sentences and words that carry the argument of each text. The emphasis system is different in every reading, so the three pages do not look like one template. Reading 3 follows a newspaper style: lead sentences, a standfirst, and an "at a glance" box.

### Fonts

Libre Baskerville for body text and Manrope for titles, navigation, and small labels.

### Layout

- **Desktop:** the title and author are on the left, and the text scrolls inside a window on the right.
- **Mobile:** the title and author move into the window, and the whole window scrolls. The navigation bar stays at the top of the window.

## Built with

- HTML for the structure of each reading, the navigation, and the author details
- CSS with nesting, written desktop-first. Phone layouts are in `@media (width <= 768px)` blocks.
- `rem`, `vw`, `dvh`, `clamp()`, and `calc()` for sizes and spacing, and logical properties such as `padding-inline` and `margin-block`
- GitHub Pages to publish the website

## Credits

Website designed and coded by Claire Ok.

Original readings by Silvia Sfligiotti, Katherine McCoy with David Frej, and Mr. Keedy. Texts are reproduced for study; all rights remain with their authors. Please refer to the original articles for their attribution and reuse terms.

This website was made for a class project in Typography & Interaction 2627.
