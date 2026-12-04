# Build a Website Like Good Dog Club

This guide follows the code in [puppy.html](puppy.html) and [CSS/style.css](CSS/style.css). Keep those files open while reading. The line numbers below point to the current code. Blank lines are only there to make the files easier to read; they do not change the website.

## 1. How the two files work together

- `puppy.html` contains the page content: headings, paragraphs, links, and images.
- `CSS/style.css` controls how that content looks: colors, spacing, columns, image crops, and mobile layout.
- The `<link>` in `puppy.html` line 9 connects the HTML file to the CSS file.
- A class such as `class="hero"` is a name in the HTML. The CSS selector `.hero` finds elements with that class. The period in `.hero` means “class”.
- An ID such as `id="the-dogs"` is a unique name. A link like `href="#the-dogs"` jumps to the element with that ID. The `#` means “ID”.

When a page looks wrong, check these connections first: the image path in `src`, the class in the HTML, and the matching selector in the CSS.

## 2. HTML: what each part is for

### Document setup — `puppy.html` lines 1–12

- **Line 1 — `<!DOCTYPE html>`:** tells the browser to use modern HTML rules.
- **Line 2 — `<html lang="en">`:** starts the document and says its main language is English. Screen readers use this information for pronunciation.
- **Line 3 — `<head>`:** starts page information that usually does not appear in the page itself.
- **Line 4 — `<meta charset="UTF-8">`:** lets the page display punctuation and symbols such as `♥`, `✳`, and `↗` correctly.
- **Line 5 — viewport setting:** tells phones to use the real device width. Without it, a phone may pretend the page is a wide desktop page and shrink everything.
- **Line 6 — theme color:** suggests a browser interface color on devices that support it. `#f6f4ed` is the warm paper color used by the design.
- **Line 7 — description:** a short summary for search results and previews. It is not the visible page introduction.
- **Line 8 — title:** names the browser tab and the page in bookmarks.
- **Line 9 — stylesheet link:** loads the CSS file. `./` means “start in the same folder as `puppy.html`”; `CSS/style.css` then goes into the `CSS` folder.
- **Line 10 — `</head>`:** closes the page information.
- **Line 11 — `<body>`:** begins the visible page content.
- **Line 12 — skip link:** lets keyboard users skip the navigation. It is visually tucked away until focused. `href="#main"` points to the `id="main"` on line 39.

### Header and navigation — lines 14–37

- **Line 14 — `<header class="site-header">`:** marks the top area of the page. `site-header` is used by CSS to style the bar.
- **Line 15 — `<div class="nav-wrap">`:** groups the logo, navigation links, and button so CSS can line them up in one row.
- **Line 16 — brand link:** clicking the logo goes to `#top`. `aria-label` gives the link a clear name for screen readers.
- **Line 17 — brand-mark span:** wraps the logo drawing. `aria-hidden="true"` means a screen reader can skip this decorative part.
- **Line 18 — `<svg viewBox="0 0 40 40">`:** starts a small vector drawing. The viewBox is its 40-by-40 drawing area; SVG stays sharp when resized.
- **Line 19 — `<path ...>`:** draws the lower, heart-like part of the paw. The long `d` value is a list of drawing directions. `currentColor` means “use the CSS text color of this element.”
- **Lines 20–23 — `<circle ...>`:** draw the four paw pads. `cx` and `cy` set each circle’s center; `r` sets its radius.
- **Line 24 — `</svg>`:** ends the vector drawing.
- **Line 25 — `</span>`:** ends the decorative logo wrapper.
- **Line 26 — brand name:** displays “good dog” and a smaller “club”. The nested `<span>` lets CSS make “club” a separate line.
- **Line 27 — `</a>`:** ends the clickable brand.
- **Line 29 — `<nav ...>`:** marks the main navigation. `aria-label` describes what this navigation is for.
- **Lines 30–32 — navigation links:** each `href="#..."` jumps to the page section whose ID has the same name: `our-belief`, `the-dogs`, or `get-ready`.
- **Line 33 — `</nav>`:** ends the group of navigation links.
- **Line 35 — CTA link:** the bordered “A good place to start” button jumps to the preparation section. The arrow is inside a `<span>` so CSS can color it separately; `aria-hidden` keeps the decorative arrow out of screen-reader wording.
- **Line 36 — `</div>`:** closes the row wrapper.
- **Line 37 — `</header>`:** ends the header.

### Hero — lines 39–70

- **Line 39 — `<main id="main">`:** identifies the page’s main content. The ID is also the destination of the skip link.
- **Line 40 — hero section:** `<section>` groups the introduction. `hero` chooses the hero styles, `section-shell` gives it a shared page width, `id="top"` is the logo link destination, and `aria-labelledby` connects the section to its heading.
- **Line 41 — `hero-copy`:** groups the text and buttons on the left side.
- **Line 42 — eyebrow:** a small introductory label. The empty `eyebrow-dot` span is a colored dot made with CSS, not an image.
- **Line 43 — main heading:** `<h1>` is the page’s main title. There should usually be one main heading per page. `<br>` forces a line break; `<em>` marks the emphasized phrase, which CSS renders in a different type style.
- **Line 44 — introduction paragraph:** gives the visitor a short explanation of the page’s idea.
- **Line 45 — `hero-actions`:** groups the two hero links so CSS can space them together.
- **Line 46 — primary action:** the button points to the dog gallery. `button` supplies shared button styling; `button-dark` chooses the dark version. The arrow span gets its own color.
- **Line 47 — secondary action:** a simpler text link points to the belief section.
- **Line 48 — `</div>`:** closes the button group.
- **Line 49 — `hero-note`:** begins a small supporting note below the buttons.
- **Line 50 — decorative symbol:** the star is hidden from screen readers because the next text carries the meaning.
- **Line 51 — note text:** `<strong>` gives the first sentence stronger emphasis; `<br>` starts the second sentence on a new line.
- **Lines 52–53 — closing `</div>` tags:** close the note and the text column.
- **Line 55 — `hero-visual`:** starts the right-side image and its decorative labels.
- **Line 56 — `hero-photo-wrap`:** creates a box around the image. CSS crops the image into a large arch and uses this box as the position reference for labels.
- **Line 57 — hero image:** `src` is the path to the file. `alt` describes what is in the image for people who cannot see it and for cases where the image cannot load.
- **Line 58 — photo label:** overlays a small label on the photo. Its empty span becomes a dot in CSS.
- **Line 59 — `</div>`:** closes the photo box.
- **Line 60 — sticker wrapper:** holds the circular “kindness” sticker. `role="img"` tells assistive technology to treat the whole badge as one image; `aria-label` supplies a short spoken description.
- **Line 61 — sticker SVG:** starts the vector badge. `aria-hidden="true"` marks the drawing as decoration.
- **Line 62 — SVG path definition:** creates a circular path named `circle-text`. The path is not visible by itself; the text uses it as a track.
- **Line 63 — curved SVG text:** `<textPath href="#circle-text">` bends the words along the path defined on line 62.
- **Lines 64–66 — closing SVG and sticker tags:** close the drawing and add a heart character in the center.
- **Line 67 — visual caption:** overlays a two-line caption near the bottom-right of the image.
- **Line 68 — `</div>`:** closes the hero visual.
- **Line 69 — hero index:** a small decorative “01 / 04” marker. It is hidden from screen readers because it is visual decoration.
- **Line 70 — `</section>`:** ends the hero section.

### Values ticker — lines 72–76

- **Line 72 — ticker wrapper:** contains the row of values. `role="group"` gives the generic `<div>` a group meaning; `aria-label` tells assistive technology what the group is for.
- **Line 73 — ticker track:** lets CSS keep all value phrases on one long row.
- **Line 74 — ticker phrases:** each `<span>` holds words and each `<b>` holds a star separator. The phrases are repeated so the row feels balanced across a wide screen. CSS clips the row at the edges.
- **Lines 75–76 — closing tags:** end the track and its wrapper.

### Belief section — lines 78–108

- **Line 78 — belief section:** `belief` selects its layout styles; `section-shell` gives it the shared width; the ID is the destination for the navigation link; `aria-labelledby` points screen readers to its heading.
- **Line 79 — `section-heading`:** groups the small label and large heading.
- **Line 80 — eyebrow:** introduces the section in small uppercase text.
- **Line 81 — section heading:** `<h2>` is the second-level heading under the page’s `<h1>`. The `<br>` controls the line break and `<em>` highlights the second line.
- **Line 82 — `</div>`:** closes that heading group.
- **Line 83 — `belief-content`:** groups the explanatory paragraphs and link on the right.
- **Line 84 — lead paragraph:** the main idea in this section, set larger and bolder by CSS.
- **Line 85 — body paragraph:** adds detail in smaller, softer text.
- **Line 86 — underlined link:** moves readers to the preparation section. Its arrow is decorated separately.
- **Line 87 — `</div>`:** closes the text group.
- **Line 88 — `belief-cards`:** begins a three-column group of short principles.
- **Lines 89–94 — first `<article>`:** one self-contained idea card. It contains a number, a decorative icon, a heading, and an explanation.
- **Line 90 — card number:** labels this principle “01”.
- **Line 91 — line icon:** uses a small text symbol instead of an image. It is hidden from screen readers because the heading explains the card.
- **Line 92 — card heading:** names the principle.
- **Line 93 — card paragraph:** explains it in one sentence.
- **Line 94 — `</article>`:** closes the first card.
- **Lines 95–100 — second `<article>`:** repeats the same card structure. The extra `belief-card-featured` class gives this middle card a different background and text color.
- **Lines 101–106 — third `<article>`:** repeats the pattern for the last principle.
- **Line 107 — `</div>`:** closes the three-card group.
- **Line 108 — `</section>`:** ends the belief section.

### Dog gallery — lines 110–135

- **Line 110 — dogs section:** sets the dark gallery background and gives the section an ID for navigation. `aria-labelledby` connects it to its heading.
- **Line 111 — `dogs-inner`:** centers the section content and applies the shared page width.
- **Line 112 — `dogs-heading`:** starts a row with the title on one side and supporting copy on the other.
- **Line 113 — inner `<div>`:** keeps the eyebrow and heading together.
- **Line 114 — eyebrow:** introduces the gallery.
- **Line 115 — gallery heading:** names the section and emphasizes its second line.
- **Lines 116–117 — description:** closes the title wrapper, then gives context for the photos.
- **Line 118 — `</div>`:** closes the heading row.
- **Line 119 — `dog-grid`:** starts the three-card image grid. This class is important: its CSS controls equal columns and spacing.
- **Lines 120–123 — first dog card:** `<article>` groups one image and its caption. `dog-card-tall` is a styling hook. The `dog-image` wrapper controls the crop; `loading="lazy"` asks the browser to wait to load this below-the-fold image until it is near the screen. The caption identifies the card. Its arrow is decorative.
- **Lines 124–127 — second dog card:** same pattern as the first. `dog-card-offset` remains as a descriptive class, but its CSS margin is now zero so it lines up with the other images.
- **Lines 128–131 — third dog card:** same pattern, with `dog-card-last` available for responsive styling. `%20` in the image path stands for a space in the filename `cute puppy.jfif`.
- **Line 132 — `</div>`:** closes the image grid.
- **Line 133 — footnote:** adds one final thought below the images. The star is decorative and hidden from screen readers.
- **Line 134 — `</div>`:** closes the centered content wrapper.
- **Line 135 — `</section>`:** ends the gallery.

### Preparation section — lines 137–164

- **Line 137 — ready section:** gives this area the `ready` class for its orange background and the ID used by navigation links.
- **Line 138 — `ready-section`:** creates the centered two-column layout.
- **Line 139 — `ready-intro`:** groups the section label, heading, short introduction, and button.
- **Line 140 — eyebrow:** tells the reader this is a preparation guide.
- **Line 141 — heading:** names the idea; `<br>` makes the line break and `<em>` styles “real life” differently.
- **Line 142 — intro paragraph:** explains why preparation matters.
- **Line 143 — button:** jumps down to the checklist on line 145. The arrow is a visual hint.
- **Line 144 — `</div>`:** closes the intro column.
- **Line 145 — `ready-list`:** starts the checklist and sets its ID so the button above can jump here.
- **Lines 146–150 — first checklist article:** the number, title, and paragraph explain the “Make time” step; the last arrow is decorative. The article keeps the step together as one item.
- **Lines 151–155 — second checklist article:** repeats the same pattern for “Make space”.
- **Lines 156–160 — third checklist article:** repeats the same pattern for “Make a commitment”.
- **Line 161 — footnote:** directs readers considering adoption toward a local shelter or rescue. It avoids pretending this sample website has a real adoption service.
- **Lines 162–164 — closing tags:** close the checklist, the two-column content wrapper, and the section.

### Closing and footer — lines 166–186

- **Line 166 — closing section:** provides a final message. `closing` styles it and `aria-labelledby` links it to the heading.
- **Line 167 — decorative star:** adds visual emphasis; hidden from screen readers.
- **Line 168 — eyebrow:** sets up the closing thought.
- **Line 169 — final heading:** gives the page a memorable closing line.
- **Line 170 — closing paragraph:** summarizes the page’s message.
- **Line 171 — back-to-top button:** links to the hero’s `id="top"`.
- **Line 172 — `</section>`:** ends the closing area.
- **Line 173 — `</main>`:** ends the page’s main content.
- **Line 175 — `<footer>`:** begins the footer, which holds the brand and final link.
- **Line 176 — footer brand link:** returns to the top. `aria-label` gives the link a clear screen-reader name.
- **Line 177 — logo wrapper:** marks the logo as decorative.
- **Line 178 — compact SVG logo:** redraws the same paw mark in one line. It uses the same path and four circles as the header logo on lines 18–23.
- **Line 179 — `</span>`:** closes the logo wrapper.
- **Line 180 — footer brand text:** repeats the brand name.
- **Line 181 — `</a>`:** closes the brand link.
- **Line 182 — footer sentence:** gives the page a small sign-off.
- **Line 183 — back-to-top link:** another easy way to return to the top.
- **Line 184 — `</footer>`:** ends the footer.
- **Line 185 — `</body>`:** ends the visible page content.
- **Line 186 — `</html>`:** ends the HTML document.

## 3. CSS: why the design looks this way

CSS follows this pattern:

```css
.hero {                 /* Select elements whose class is hero */
    color: var(--ink);  /* Set a property to a value */
}
```

The selector chooses *what* to style. The declarations inside `{ }` choose *how* to style it. A declaration is written `property: value;`.

### Colors and shared settings — `style.css` lines 1–14

- `:root` means the top of the document. Variables written here can be reused throughout the stylesheet.
- `color-scheme: light` tells the browser this page is designed for a light interface.
- `--paper`, `--paper-deep`, `--ink`, `--ink-soft`, `--green`, `--orange`, `--yellow`, and `--white` are named colors. `var(--orange)` later means “use the value stored in `--orange`”. Change one variable to recolor many parts at once.
- `--line` stores a partly transparent border color. `rgba(red, green, blue, alpha)` uses `alpha` for transparency; `.18` is 18% opaque.
- `--serif` and `--sans` are font lists. The browser tries the first font and falls back to the next if it is not installed. The serif face gives selected words a softer editorial look; the sans-serif face keeps most text clear.
- The closing `}` ends the variable block.

### Page-wide defaults — lines 16–41

- `* { box-sizing: border-box; }` applies to every element. With `border-box`, a declared width includes padding and border, which makes layout math easier.
- `html { overflow-x: clip; scroll-behavior: smooth; }` clips accidental content outside the screen and makes in-page links scroll smoothly.
- In `body`, `margin: 0` removes the browser’s default white border around the page. `overflow-x: hidden` prevents a horizontal scrollbar. The background and text colors use the shared variables. `font-family` uses the sans font list. `-webkit-font-smoothing` makes text look smoother in browsers that support it.
- `img { display: block; max-width: 100%; }` removes a small baseline gap below images and stops them from becoming wider than their container.
- `a { color: inherit; }` makes links start with the surrounding text color; individual button styles can still change it.
- `::selection` styles text while the visitor highlights it with the mouse or keyboard.
- `.skip-link` positions the keyboard shortcut offscreen, gives it a high stacking order, padding, rounded corners, and a dark background. `.skip-link:focus` moves it back onscreen when a keyboard user tabs to it.
- `.section-shell` sets a maximum width of 1240 pixels; on smaller screens it uses the screen width minus 96 pixels. `margin-inline: auto` centers it horizontally.

### Header and navigation — lines 43–69

- `.site-header` is positioned relative so its `z-index` can place it above nearby content. The border separates it from the hero. Its slightly transparent background adds softness.
- `.nav-wrap` uses a maximum width and a minimum height. `margin-inline: auto` centers it. `display: flex` puts its children in a row; `align-items: center` centers them vertically; `justify-content: space-between` spreads them out; `gap` leaves space if the row gets tight.
- `.brand` uses inline flex to keep the icon and name together. `gap` separates them; `text-decoration: none` removes the normal link underline.
- `.brand-mark` uses CSS Grid to center the icon. Width, height, and color control its size and appearance.
- `.brand-mark svg` fills its wrapper.
- `.brand-name` sets size, weight, tight letter spacing, and line height. Its nested `span` becomes a smaller uppercase second line.
- `.main-nav` uses flex to lay out its links. `gap: clamp(22px, 3vw, 48px)` makes spacing responsive: never below 22 pixels, usually 3% of screen width, never above 48 pixels. Auto left margin moves it toward the right; the right margin separates it from the button.
- `.main-nav a, .nav-cta` share font size, weight, and no underline.
- `.main-nav a` uses the softer text color and a quick color transition. `:hover` changes the link to orange when the pointer is over it.
- `.nav-cta` adds padding, a thin border, and a pill-shaped corner radius. Its transition makes the hover color change smooth.
- `.nav-cta span` separates the arrow from the text and colors it orange.
- `.nav-cta:hover` fills the button dark and changes its text to near-white.

### Hero — lines 71–104

- `.hero` is a two-column CSS Grid. The numbers `.94fr` and `1.06fr` give the image side a little more width than the text side. `align-items: center` aligns both columns vertically. `gap: clamp(...)` adapts the space between them. `min-height` gives the first screen room to breathe; top and bottom padding create inner space.
- `.hero-copy` is placed above overlapping decorations with `z-index`. Its bottom padding nudges the text group slightly.
- `.eyebrow` uses flex to line up its dot and words. `letter-spacing` and uppercase text make it feel like a small label. The margin creates space beneath it.
- `.eyebrow-dot` sets the dot’s size, shape, orange color, and soft outer ring using `box-shadow`.
- `h1, h2, h3, p { margin-top: 0; }` removes inconsistent default top margins. Other margins are set where needed.
- `h1, h2` share the sans font, medium weight, and tight letter spacing.
- `.hero h1` limits heading width, sets a responsive size with `clamp(min, preferred, max)`, and uses tight line spacing for a bold headline.
- `h1 em, h2 em` colors emphasized words orange and switches them to the serif font with a lighter weight.
- `.hero-intro` limits paragraph width, sets its color and font size, and uses `line-height: 1.8` to make multiple lines easy to read.
- `.hero-actions` lines up buttons with flex. `flex-wrap` lets them move to another line on narrow screens; `gap` gives them space.
- `.button` is the shared button recipe: flex centers its words and arrow; `min-height` and padding give it a comfortable hit area; border and radius create the pill; font rules set its label; transitions animate hover changes.
- `.button:hover` lifts a button by two pixels.
- `.button-dark` gives the primary button its dark fill and light text. Its nested `span` makes the arrow yellow. Its hover rule shifts to the green color.
- `.text-link, .underlined-link` share alignment, gap, font, and no underline. Their arrow spans get orange color and a larger size.
- `.hero-note` lines up the small icon and its text; margin separates it from the buttons.
- `.note-icon` uses grid to center its symbol in a circle; its border, size, color, and font size define the circle.
- `.hero-note p` resets paragraph margin and sets small type. `.hero-note strong` gives the important phrase a stronger color and slightly larger size.
- `.hero-visual` is the positioning parent for the sticker and caption. `min-width: 0` allows a grid child to shrink instead of forcing the page wider. Padding leaves room around overlays.
- `.hero-photo-wrap` hides anything outside its edges, sets a responsive height with `clamp`, and creates the arch with large top corner radii. The background color appears before the image loads.
- `.hero-photo` fills the wrapper. `object-fit: cover` scales and crops the photo to fill it without stretching faces; `object-position: center` chooses the crop’s center.
- `.photo-label` is positioned over the bottom-left of the image. Flex aligns its dot and label. Padding, border, pill radius, translucent background, color, and bold small text make it readable on the photo.
- `.photo-label span` draws the small orange dot.
- `.hero-sticker` is positioned near the upper-right of the visual. Grid centers the heart; equal width and height plus `border-radius: 50%` make a circle. The yellow fill and slight rotation add a playful sticker effect.
- `.hero-sticker svg` fills the sticker, sits over it, allows the circular text to reach its edges, and rotates slowly with the `spin` animation.
- `.hero-sticker text` sets the SVG text fill, font, weight, and letter spacing.
- `.sticker-heart` sets the center heart size.
- `.visual-caption` sits over the lower-right of the photo with its own paper-colored block and serif type. The nested span gets smaller, softer text.
- `.hero-index` places a small marker at the hero’s lower-right. `writing-mode: vertical-rl` turns it vertical.

### Ticker and belief cards — lines 106–127

- `.ticker` clips the long row, draws top and bottom borders, and uses the deeper paper color.
- `.ticker-track` uses flex, keeps the row at its natural content width with `min-width: max-content`, adds gaps and padding, and sets its color. The wrapper clips it so the long row does not widen the page.
- `.ticker-track span` styles the value phrases as small uppercase labels. `.ticker-track b` colors and sizes the separators.
- `.belief` uses a two-column grid for the heading and description, with large top/bottom padding and a column gap.
- `.section-heading .eyebrow`, `.dogs-heading .eyebrow`, and `.ready-intro .eyebrow` share the same space below their small labels.
- `.belief h2, .dogs h2, .ready h2, .closing h2` share a bottom margin, responsive size, and line spacing.
- `.belief-content` aligns its text to the bottom of the grid row, limits width, and adds a small bottom adjustment.
- `.belief-lead` is larger and heavier than the paragraph below it. `.belief-body` uses softer color, smaller text, and generous line spacing.
- `.underlined-link` draws a bottom border to make the link feel like a deliberate text action.
- `.belief-cards` starts a new grid row across both columns (`grid-column: 1 / -1`). `repeat(3, 1fr)` makes three equal columns. The gap and top margin space the cards.
- `.belief-card` is a positioning parent for its number. Its min-height keeps the three cards consistent; padding, border, and background define the card.
- `.belief-card-featured` gives the center card a green background and light text.
- `.card-number` is positioned in the top-right of each card and styled as a small index. The featured card gets a lighter number color.
- `.line-icon` centers a symbol in a bordered circle. The featured version changes the border color so it remains visible on green.
- `.belief-card h3` sets the heading spacing, font, and size. `.belief-card p` limits paragraph width, removes its default margin, and sets softer small text. The featured paragraph uses a lighter color for contrast.

### Dog gallery — lines 129–144 (the section you asked to align)

- `.dogs` clips anything that reaches past the dark section edges, sets the dark background, and makes default text white.
- `.dogs-inner` gives the gallery generous vertical spacing.
- `.dogs-heading` uses flex to put the title group and short description side by side and align their bottoms.
- `.dogs-heading .eyebrow` changes the label to a warm pale color. `.dogs h2 em` makes the emphasized words yellow on the dark background.
- `.dogs-heading > p` means “a paragraph that is a direct child of `.dogs-heading`.” It limits its width and sets softer text.
- `.dog-grid` uses three equal columns. `minmax(0, 1fr)` means each column can shrink evenly without being forced wider by its content. `gap` is the space between cards; `margin-top` separates the cards from the heading.
- `.dog-card` uses `min-width: 0` so its content can shrink inside the grid.
- `.dog-card-offset { margin-top: 0; }` cancels the old vertical offset, so the middle image aligns with the others.
- `.dog-image` creates a square image frame with `aspect-ratio: 1 / 1`. `overflow: hidden` hides the parts cropped outside the square. The background color is a fallback while the photo loads.
- `.dog-image img` fills the square exactly. `object-fit: cover` crops extra edges while keeping the photo’s proportions. The transition makes the later hover zoom smooth.
- `.dog-card:hover .dog-image img` slightly zooms the photo while the visitor points at the card.
- `.dog-card-caption` spreads the caption and arrow across the card, adds space above, and styles its small uppercase text.
- `.dog-card-caption span:last-child` selects only the last span in the caption, which is the arrow.
- `.dogs-footnote` centers the final note below the cards. Its nested span colors the decorative star.

### Preparation, closing, and footer — lines 146–178

- `.ready` creates the orange preparation section and clips its decorative circles.
- `.ready::before` and `.ready::after` are decorative circles drawn with CSS. `content: ''` is required for a pseudo-element to exist. Their different sizes and positions create layered rings.
- `.ready-section` is placed above those rings with `z-index: 1`. It uses a two-column grid, a gap, and vertical padding.
- `.ready-intro` aligns the introduction at the top. Its eyebrow gets a darker readable color.
- `.ready h2` adds space below the heading; `.ready h2 em` makes the emphasized words white.
- `.ready-intro > p:not(.eyebrow)` selects paragraphs inside the intro except the small label. The selector is precise so the label does not inherit paragraph styling.
- `.button-outline` styles the secondary button with a dark outline and transparent fill. Its span sets the arrow size; its hover rule fills the button dark and makes the text white.
- `.ready-list` gives the checklist a tiny top alignment adjustment.
- `.ready-item` uses a three-column grid: number, main text, arrow. Padding separates each step; the top border divides the rows.
- `.ready-num` styles the step number. `.ready-item h3` styles the step title. `.ready-item p` limits the description width and sets line spacing.
- `.ready-arrow` colors the decorative arrow white.
- `.ready-footnote` limits the note width and indents it so it lines up with the checklist text rather than the step number.
- `.closing` creates a centered final section with generous vertical spacing. `position: relative` allows future decorations to be placed inside it.
- `.closing-mark` styles the small star. `.closing .eyebrow` centers the label. `.closing h2` sets the large responsive heading. `.closing > p:not(.eyebrow)` styles the one regular paragraph without changing the label. `.closing .button` centers the button.
- `.site-footer` uses flex to put the brand, note, and return link in a row. `max(48px, calc((100% - 1240px) / 2))` gives it at least 48 pixels of side padding and more padding on very wide screens so it aligns with the centered content.
- `.footer-brand .brand-mark` and `.footer-brand .brand-name` make the repeated logo smaller in the footer.
- `.site-footer > p` selects only the direct footer paragraph. `.back-top` styles the final link; its hover rule changes it to orange.

### Animation and responsive layout — lines 180–249

- `@keyframes spin` defines an animation named `spin`. It starts at its default angle and ends at 360 degrees; the sticker uses it on line 99.
- **Line 182 — tablet breakpoint:** `@media (max-width: 900px)` means the rules inside apply at 900 pixels wide or narrower.
- **Line 183 — shared section width:** narrows the content to the screen minus 56 pixels, but never lets it exceed 720 pixels.
- **Line 184 — nav width and height:** uses smaller side margins and a slightly shorter header.
- **Line 185 — hero grid:** keeps two columns but reduces the gap and vertical padding. `min-height: 0` lets the hero be only as tall as its contents.
- **Line 186 — hero title size:** uses a smaller responsive size so the title fits a tablet.
- **Line 187 — hero photo height:** sets a tablet-friendly fixed height.
- **Line 188 — belief section spacing:** reduces the gap between columns and the vertical padding.
- **Line 189 — belief cards spacing:** reduces the empty space above the cards.
- **Line 190 — belief card size:** slightly increases minimum height for the narrower card width and reduces padding.
- **Line 191 — preparation section:** changes the column proportions and gap, then reduces vertical padding.
- **Line 192 — closing brace:** ends the 900-pixel media query.
- **Line 194 — phone breakpoint:** `@media (max-width: 650px)` applies the rules inside on narrower screens.
- **Line 195 — section width:** leaves 20 pixels of space on each side of the screen.
- **Line 196 — nav width and height:** leaves 18 pixels on each side and shortens the header.
- **Line 197 — logo icon:** shrinks the paw symbol.
- **Line 198 — logo text:** shrinks the brand name.
- **Line 199 — desktop links:** hides the row of three navigation links because there is not enough room. The separate CTA stays visible.
- **Line 200 — CTA button:** reduces its padding and type size.
- **Line 201 — CTA arrow:** reduces the space before its arrow.
- **Line 202 — hero layout:** switches from a two-column grid to a vertical flex layout, with the text first and image below it. The gap and padding are tuned for a phone.
- **Line 203 — hero text padding:** removes the desktop padding adjustment.
- **Line 204 — small labels:** tightens their lower margin and font size.
- **Line 205 — hero heading:** tightens its margin and uses a phone-sized `clamp()` range.
- **Line 206 — intro paragraph:** sets a readable width, tighter bottom spacing, and smaller text.
- **Line 207 — hero buttons:** reduces the space between the links.
- **Line 208 — all buttons:** makes buttons a little shorter, narrows their side padding, reduces the arrow gap, and shrinks the label.
- **Line 209 — hero note:** moves the note closer to the buttons.
- **Line 210 — hero image area:** reduces right padding so the image can use more of the phone width.
- **Line 211 — hero photo:** sets a height based on the phone width, with a 430-pixel maximum, and rounds the arch slightly differently.
- **Line 212 — sticker:** moves it closer to the image edge and shrinks it.
- **Line 213 — sticker lettering:** adjusts the circular words to fit the smaller sticker.
- **Line 214 — sticker heart:** shrinks the center heart.
- **Line 215 — image caption:** nudges the caption toward the edge and reduces its type size.
- **Line 216 — hero index:** hides the narrow vertical page marker on phones.
- **Line 217 — ticker spacing:** reduces the gaps and vertical padding between values.
- **Line 218 — ticker text:** makes the uppercase phrases smaller.
- **Line 219 — belief section:** changes the layout from grid to normal block flow and reduces vertical padding.
- **Line 220 — section headings:** keeps the major headings within a phone-sized range.
- **Line 221 — belief copy:** adds a gap between the title and the text below it.
- **Line 222 — lead paragraph:** reduces its size slightly.
- **Line 223 — body paragraph:** reduces its size slightly.
- **Line 224 — belief cards:** changes three columns to one, tightens the gaps, and reduces the space above them.
- **Line 225 — belief cards:** lets each card size itself to its content and reduces padding.
- **Line 226 — card headings:** reduces the gap above each card title.
- **Line 227 — dog section:** reduces its top and bottom padding.
- **Line 228 — dog heading:** stacks the heading and description instead of keeping them side by side.
- **Line 229 — dog description:** allows more width, adds separation below the heading, and slightly reduces the text size.
- **Line 230 — dog gallery:** stacks all three cards in a single column, with equal gaps and less space above the row.
- **Line 231 — dog cards:** removes special grid placement, widths, and vertical offsets so each card fills the same column.
- **Line 232 — dog captions:** makes their text smaller and slightly reduces letter spacing.
- **Line 233 — gallery footnote:** aligns it to the left, starts it at the top, moves it closer to the cards, and reduces its text size.
- **Line 234 — preparation section:** stacks its two columns and reduces vertical padding.
- **Line 235 — preparation intro:** adds space between the intro and the list.
- **Line 236 — preparation paragraph:** lets it use more width and slightly increases its phone text size.
- **Line 237 — checklist rows:** narrows the number and arrow columns, reduces gaps, and tightens vertical padding.
- **Line 238 — checklist titles:** reduces their size.
- **Line 239 — checklist descriptions:** reduces their size.
- **Line 240 — checklist footnote:** reduces its indent so it lines up with the phone layout.
- **Line 241 — closing section:** reduces vertical padding.
- **Line 242 — closing heading:** uses a phone-sized responsive range.
- **Line 243 — footer:** allows items to wrap, sets a smaller minimum height, and uses phone-sized side padding.
- **Line 244 — footer sentence:** moves the sentence to its own row, uses the full width, and adds a little top spacing.
- **Line 245 — closing brace:** ends the phone media query.
- **Line 247 — reduced-motion setting:** checks whether the visitor has asked their device for reduced motion.
- **Line 248 — reduced-motion rule:** makes smooth scrolling instant and reduces animation and transition times to almost zero.
- **Line 249 — closing brace:** ends the reduced-motion media query.

## 4. The image sizing idea in plain English

The gallery HTML puts each photo inside a `div.dog-image`. That wrapper is the frame. CSS sets the frame to a square with `aspect-ratio: 1 / 1`. The image itself gets `width: 100%` and `height: 100%`, so it fills the frame. `object-fit: cover` means “fill the frame, crop any extra edges, and do not stretch the photo.”

If you prefer to see every part of each photo, change `cover` to `contain`. The full image will show, but some frames may have empty space. For a more horizontal frame, change the ratio to `4 / 3`; for a taller frame, try `3 / 4`.

## 5. Try these safe edits

1. **Change the main accent:** edit `--orange` near the top of `style.css`. All elements using `var(--orange)` update together.
2. **Change a headline:** edit the text inside the `<h1>` in `puppy.html`. Keep the opening and closing tags.
3. **Change a gallery photo:** update one `src` on lines 121, 125, or 129. The file must exist in the `Images` folder, and spelling and extension must match exactly.
4. **Change the crop:** edit `.dog-image img { object-fit: cover; }`. This is the key property that makes different photo shapes fill identical frames cleanly.
5. **Add another card:** copy one whole `<article class="dog-card">...</article>` inside `.dog-grid`. The grid will place it automatically, but for four cards you may want to change the CSS columns to `repeat(2, minmax(0, 1fr))`.

## 6. A good order for building your own page

1. Write the HTML sections and their words first.
2. Give sections and elements useful classes and IDs.
3. Add the CSS file link in the `<head>`.
4. Style the page-wide colors, fonts, and widths.
5. Build the desktop layout with Grid or Flexbox.
6. Give images a frame and decide whether `cover` or `contain` is right.
7. Add media queries for smaller screens.
8. Check keyboard links, alt text, and reduced-motion behavior.

The main pattern to remember is: **HTML gives the page meaning and structure; CSS gives that structure its appearance and layout.**
