# CSS PROPERTY CHEAT SHEET
### Complete Reference Guide for Web Development

---

# 1. TEXT & FONT PROPERTIES

Used to control text appearance, size, spacing, and alignment.

| Property | Description | Example |
|---|---|---|
| `color` | Sets text color | `color: red;` |
| `font-size` | Sets text size | `font-size: 16px;` |
| `font-family` | Sets font type | `font-family: Arial;` |
| `font-weight` | Controls text thickness | `font-weight: bold;` |
| `font-style` | Sets normal or italic text | `font-style: italic;` |
| `text-align` | Aligns text horizontally | `text-align: center;` |
| `text-decoration` | Adds or removes text decoration | `text-decoration: none;` |
| `text-transform` | Changes text capitalization | `text-transform: uppercase;` |
| `text-indent` | Indents the first line | `text-indent: 20px;` |
| `text-shadow` | Adds shadow to text | `text-shadow: 2px 2px gray;` |
| `line-height` | Controls spacing between lines | `line-height: 1.5;` |
| `letter-spacing` | Controls spacing between letters | `letter-spacing: 2px;` |
| `word-spacing` | Controls spacing between words | `word-spacing: 5px;` |
| `white-space` | Controls whitespace and wrapping | `white-space: nowrap;` |
| `text-overflow` | Controls overflowing text | `text-overflow: ellipsis;` |
| `overflow-wrap` | Controls long word wrapping | `overflow-wrap: break-word;` |

---

# 2. BACKGROUND PROPERTIES

Used to control element backgrounds.

| Property | Description | Example |
|---|---|---|
| `background-color` | Sets background color | `background-color: white;` |
| `background-image` | Sets a background image | `background-image: url("bg.jpg");` |
| `background-size` | Controls background image size | `background-size: cover;` |
| `background-position` | Sets image position | `background-position: center;` |
| `background-repeat` | Controls image repetition | `background-repeat: no-repeat;` |
| `background-attachment` | Controls background scrolling | `background-attachment: fixed;` |
| `background-clip` | Defines background painting area | `background-clip: padding-box;` |
| `background-origin` | Sets background positioning area | `background-origin: border-box;` |
| `background` | Shorthand for background properties | `background: red;` |

---

# 3. BOX MODEL PROPERTIES

Every HTML element is treated as a rectangular box.

The CSS Box Model consists of:

1. Content
2. Padding
3. Border
4. Margin

| Property | Description | Example |
|---|---|---|
| `width` | Sets element width | `width: 300px;` |
| `height` | Sets element height | `height: 200px;` |
| `min-width` | Sets minimum width | `min-width: 200px;` |
| `max-width` | Sets maximum width | `max-width: 1200px;` |
| `min-height` | Sets minimum height | `min-height: 100px;` |
| `max-height` | Sets maximum height | `max-height: 500px;` |
| `margin` | Sets outer spacing | `margin: 20px;` |
| `margin-top` | Sets top outer spacing | `margin-top: 10px;` |
| `margin-bottom` | Sets bottom outer spacing | `margin-bottom: 10px;` |
| `margin-left` | Sets left outer spacing | `margin-left: 10px;` |
| `margin-right` | Sets right outer spacing | `margin-right: 10px;` |
| `padding` | Sets inner spacing | `padding: 15px;` |
| `padding-top` | Sets top inner spacing | `padding-top: 10px;` |
| `padding-bottom` | Sets bottom inner spacing | `padding-bottom: 10px;` |
| `padding-left` | Sets left inner spacing | `padding-left: 10px;` |
| `padding-right` | Sets right inner spacing | `padding-right: 10px;` |
| `border` | Sets all borders | `border: 1px solid black;` |
| `box-sizing` | Controls box size calculation | `box-sizing: border-box;` |
| `box-shadow` | Adds shadow around an element | `box-shadow: 0 2px 5px gray;` |
| `outline` | Adds an outline outside the border | `outline: 2px solid blue;` |

### Important: Box Sizing

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

`border-box` makes the declared width and height include content, padding, and border.

---

# 4. DISPLAY PROPERTIES

Controls how elements are displayed.

| Value | Description |
|---|---|
| `display: block` | Takes the available width by default and starts on a new line |
| `display: inline` | Takes only the required width; width and height do not apply normally |
| `display: inline-block` | Behaves inline but supports width and height |
| `display: none` | Completely removes the element from layout |
| `display: flex` | Creates a flexible layout |
| `display: grid` | Creates a grid layout |
| `display: inline-flex` | Creates an inline flex container |
| `display: inline-grid` | Creates an inline grid container |
| `display: table` | Makes an element behave like a table |
| `display: list-item` | Makes an element behave like a list item |

---

# 5. FLEXBOX PROPERTIES

Used to arrange elements in rows or columns.

### Flex Container Properties

| Property | Description | Example |
|---|---|---|
| `display` | Enables Flexbox | `display: flex;` |
| `flex-direction` | Sets main axis direction | `flex-direction: row;` |
| `flex-wrap` | Controls wrapping | `flex-wrap: wrap;` |
| `flex-flow` | Shorthand for direction and wrapping | `flex-flow: row wrap;` |
| `justify-content` | Aligns items along the main axis | `justify-content: center;` |
| `align-items` | Aligns items along the cross axis | `align-items: center;` |
| `align-content` | Aligns multiple flex lines | `align-content: center;` |
| `gap` | Sets spacing between items | `gap: 20px;` |
| `row-gap` | Sets row spacing | `row-gap: 10px;` |
| `column-gap` | Sets column spacing | `column-gap: 20px;` |

### Flex Item Properties

| Property | Description | Example |
|---|---|---|
| `flex-grow` | Controls how much an item grows | `flex-grow: 1;` |
| `flex-shrink` | Controls how much an item shrinks | `flex-shrink: 1;` |
| `flex-basis` | Sets initial item size | `flex-basis: 200px;` |
| `flex` | Shorthand for grow, shrink, and basis | `flex: 1;` |
| `order` | Changes item order | `order: 2;` |
| `align-self` | Overrides individual item alignment | `align-self: center;` |

### Important Flexbox Values

```css
justify-content: flex-start;
justify-content: flex-end;
justify-content: center;
justify-content: space-between;
justify-content: space-around;
justify-content: space-evenly;

align-items: flex-start;
align-items: flex-end;
align-items: center;
align-items: stretch;
align-items: baseline;

flex-direction: row;
flex-direction: column;
flex-direction: row-reverse;
flex-direction: column-reverse;
```

---

# 6. CSS GRID PROPERTIES

Used to create two-dimensional layouts with rows and columns.

| Property | Description | Example |
|---|---|---|
| `display` | Enables Grid | `display: grid;` |
| `grid-template-columns` | Defines columns | `grid-template-columns: 1fr 1fr;` |
| `grid-template-rows` | Defines rows | `grid-template-rows: 100px 200px;` |
| `grid-template-areas` | Defines named grid areas | `grid-template-areas: "header header";` |
| `grid-column` | Controls column placement and span | `grid-column: span 2;` |
| `grid-row` | Controls row placement and span | `grid-row: span 2;` |
| `grid-area` | Assigns an item to a grid area | `grid-area: header;` |
| `grid-auto-columns` | Defines automatically created columns | `grid-auto-columns: 100px;` |
| `grid-auto-rows` | Defines automatically created rows | `grid-auto-rows: 100px;` |
| `grid-auto-flow` | Controls automatic item placement | `grid-auto-flow: row;` |
| `gap` | Sets row and column spacing | `gap: 20px;` |
| `row-gap` | Sets row spacing | `row-gap: 10px;` |
| `column-gap` | Sets column spacing | `column-gap: 20px;` |
| `justify-items` | Aligns items horizontally | `justify-items: center;` |
| `align-items` | Aligns items vertically | `align-items: center;` |
| `place-items` | Shorthand for align-items and justify-items | `place-items: center;` |
| `justify-content` | Aligns the grid horizontally | `justify-content: center;` |
| `align-content` | Aligns the grid vertically | `align-content: center;` |
| `place-content` | Shorthand for content alignment | `place-content: center;` |

### Useful Grid Example

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}
```

---

# 7. POSITION PROPERTIES

Controls the position of elements.

### Position Values

| Property / Value | Description |
|---|---|
| `position: static` | Default positioning |
| `position: relative` | Positions relative to its normal position |
| `position: absolute` | Positions relative to the nearest positioned ancestor |
| `position: fixed` | Positions relative to the viewport |
| `position: sticky` | Switches between relative and fixed-like positioning while scrolling |

### Position Control Properties

| Property | Description | Example |
|---|---|---|
| `top` | Sets distance from the top | `top: 10px;` |
| `bottom` | Sets distance from the bottom | `bottom: 10px;` |
| `left` | Sets distance from the left | `left: 10px;` |
| `right` | Sets distance from the right | `right: 10px;` |
| `inset` | Shorthand for top, right, bottom, and left | `inset: 0;` |
| `z-index` | Controls stacking order | `z-index: 10;` |

---

# 8. BORDER PROPERTIES

Controls element borders.

| Property | Description | Example |
|---|---|---|
| `border` | Sets all borders | `border: 1px solid black;` |
| `border-width` | Sets border thickness | `border-width: 2px;` |
| `border-style` | Sets border style | `border-style: solid;` |
| `border-color` | Sets border color | `border-color: red;` |
| `border-radius` | Rounds element corners | `border-radius: 10px;` |
| `border-top` | Sets top border | `border-top: 1px solid black;` |
| `border-bottom` | Sets bottom border | `border-bottom: 1px solid black;` |
| `border-left` | Sets left border | `border-left: 1px solid black;` |
| `border-right` | Sets right border | `border-right: 1px solid black;` |
| `border-collapse` | Controls table border collapsing | `border-collapse: collapse;` |
| `border-spacing` | Sets spacing between table cells | `border-spacing: 5px;` |

### Border Styles

```css
border-style: solid;
border-style: dashed;
border-style: dotted;
border-style: double;
border-style: groove;
border-style: ridge;
border-style: inset;
border-style: outset;
border-style: none;
```

---

# 9. IMAGE & MEDIA PROPERTIES

Controls how images and replaced elements appear.

| Property | Description | Example |
|---|---|---|
| `object-fit` | Controls how an image fits its container | `object-fit: cover;` |
| `object-position` | Controls image positioning | `object-position: center;` |
| `aspect-ratio` | Sets width-to-height ratio | `aspect-ratio: 16 / 9;` |
| `opacity` | Controls transparency | `opacity: 0.5;` |
| `filter` | Applies visual effects | `filter: grayscale(100%);` |
| `clip-path` | Clips an element into a shape | `clip-path: circle(50%);` |

### Object Fit Values

```css
object-fit: fill;
object-fit: contain;
object-fit: cover;
object-fit: none;
object-fit: scale-down;
```

---

# 10. TRANSITION & TRANSFORM PROPERTIES

Used to create smooth visual effects.

### Transition Properties

| Property | Description | Example |
|---|---|---|
| `transition` | Shorthand for transition settings | `transition: all 0.3s ease;` |
| `transition-property` | Specifies which property changes | `transition-property: background-color;` |
| `transition-duration` | Sets transition duration | `transition-duration: 0.3s;` |
| `transition-timing-function` | Controls transition speed pattern | `transition-timing-function: ease;` |
| `transition-delay` | Delays transition start | `transition-delay: 0.2s;` |

### Transform Properties

| Property | Description | Example |
|---|---|---|
| `transform` | Moves, rotates, scales, or skews an element | `transform: scale(1.2);` |
| `transform-origin` | Sets transformation origin | `transform-origin: center;` |
| `transform-style` | Controls 3D transform behavior | `transform-style: preserve-3d;` |
| `perspective` | Sets 3D viewing perspective | `perspective: 500px;` |

### Common Transform Functions

```css
transform: translateX(20px);
transform: translateY(20px);
transform: translate(20px, 10px);

transform: scale(1.2);
transform: scaleX(1.2);
transform: scaleY(1.2);

transform: rotate(45deg);

transform: skew(10deg);
transform: skewX(10deg);
transform: skewY(10deg);
```

---

# 11. ANIMATION PROPERTIES

Used to create animations without JavaScript.

| Property | Description | Example |
|---|---|---|
| `animation` | Shorthand for animation settings | `animation: move 2s infinite;` |
| `animation-name` | Sets animation name | `animation-name: move;` |
| `animation-duration` | Sets animation duration | `animation-duration: 2s;` |
| `animation-delay` | Delays animation start | `animation-delay: 1s;` |
| `animation-iteration-count` | Sets repetition count | `animation-iteration-count: infinite;` |
| `animation-direction` | Controls animation direction | `animation-direction: alternate;` |
| `animation-timing-function` | Controls animation speed | `animation-timing-function: ease;` |
| `animation-fill-mode` | Controls styles before/after animation | `animation-fill-mode: forwards;` |
| `animation-play-state` | Pauses or runs animation | `animation-play-state: paused;` |

### Keyframes Example

```css
@keyframes move {
    from {
        transform: translateX(0);
    }

    to {
        transform: translateX(100px);
    }
}

.box {
    animation: move 2s ease infinite alternate;
}
```

---

# 12. RESPONSIVE DESIGN

Used to make websites work on mobile, tablet, and desktop screens.

### Important Features

| Feature | Description |
|---|---|
| `@media` | Applies CSS based on media conditions |
| `@container` | Applies CSS based on container size |
| `max-width` | Limits maximum width |
| `min-width` | Sets minimum width |
| `max-height` | Limits maximum height |
| `min-height` | Sets minimum height |
| `flex-wrap` | Allows flex items to wrap |
| `flex-direction` | Changes flex direction |
| `grid-template-columns` | Controls grid columns |
| `clamp()` | Sets responsive minimum, preferred, and maximum values |

### Media Query Example

```css
.container {
    display: flex;
    gap: 20px;
}

@media (max-width: 768px) {
    .container {
        flex-direction: column;
    }
}
```

### Responsive Font Example

```css
h1 {
    font-size: clamp(24px, 4vw, 48px);
}
```

---

# 13. OVERFLOW & VISIBILITY PROPERTIES

Controls content visibility and overflow behavior.

| Property | Description | Example |
|---|---|---|
| `overflow` | Controls overflowing content | `overflow: hidden;` |
| `overflow-x` | Controls horizontal overflow | `overflow-x: auto;` |
| `overflow-y` | Controls vertical overflow | `overflow-y: scroll;` |
| `visibility` | Controls element visibility | `visibility: hidden;` |
| `opacity` | Controls transparency | `opacity: 0;` |
| `clip-path` | Clips visible content | `clip-path: circle(50%);` |

### Overflow Values

```css
overflow: visible;
overflow: hidden;
overflow: scroll;
overflow: auto;
```

---

# 14. CURSOR & USER INTERACTION PROPERTIES

Controls mouse interaction and user behavior.

| Property | Description | Example |
|---|---|---|
| `cursor` | Changes mouse pointer | `cursor: pointer;` |
| `pointer-events` | Controls pointer interaction | `pointer-events: none;` |
| `user-select` | Controls text selection | `user-select: none;` |
| `resize` | Allows element resizing | `resize: both;` |
| `scroll-behavior` | Controls scrolling behavior | `scroll-behavior: smooth;` |
| `scroll-snap-type` | Controls scroll snapping | `scroll-snap-type: y mandatory;` |
| `scroll-snap-align` | Sets snap alignment | `scroll-snap-align: start;` |
| `touch-action` | Controls touch gestures | `touch-action: pan-y;` |
| `accent-color` | Sets accent color of form controls | `accent-color: purple;` |

---

# 15. LIST & TABLE PROPERTIES

### List Properties

| Property | Description | Example |
|---|---|---|
| `list-style` | Shorthand for list styling | `list-style: none;` |
| `list-style-type` | Sets bullet or numbering type | `list-style-type: square;` |
| `list-style-position` | Sets marker position | `list-style-position: inside;` |
| `list-style-image` | Sets custom list marker image | `list-style-image: url("icon.png");` |

### Table Properties

| Property | Description | Example |
|---|---|---|
| `border-collapse` | Controls border collapsing | `border-collapse: collapse;` |
| `border-spacing` | Controls cell spacing | `border-spacing: 5px;` |
| `table-layout` | Controls table layout algorithm | `table-layout: fixed;` |
| `caption-side` | Sets caption position | `caption-side: bottom;` |
| `empty-cells` | Controls empty cell visibility | `empty-cells: hide;` |

---

# 16. PSEUDO-CLASSES

Pseudo-classes are selectors, NOT CSS properties.

They apply styles based on element states or positions.

| Pseudo-class | Description |
|---|---|
| `:hover` | When the mouse moves over an element |
| `:active` | While an element is being activated |
| `:focus` | When an element receives focus |
| `:focus-visible` | When focus should be visibly indicated |
| `:visited` | For visited links |
| `:link` | For unvisited links |
| `:first-child` | Selects the first child |
| `:last-child` | Selects the last child |
| `:nth-child()` | Selects children by position |
| `:nth-of-type()` | Selects elements by type and position |
| `:checked` | Selects checked inputs |
| `:disabled` | Selects disabled elements |
| `:enabled` | Selects enabled elements |
| `:required` | Selects required form elements |
| `:valid` | Selects valid form elements |
| `:invalid` | Selects invalid form elements |
| `:not()` | Excludes matching elements |
| `:is()` | Groups matching selectors |
| `:where()` | Groups selectors with zero specificity |
| `:root` | Selects the document root element |
| `:empty` | Selects elements with no children |

### Example

```css
button:hover {
    background-color: blue;
}

input:focus {
    border-color: purple;
}

li:first-child {
    color: red;
}

li:nth-child(2) {
    color: green;
}
```

---

# 17. PSEUDO-ELEMENTS

Pseudo-elements style specific parts of an element.

| Pseudo-element | Description |
|---|---|
| `::before` | Inserts content before an element's content |
| `::after` | Inserts content after an element's content |
| `::first-letter` | Styles the first letter |
| `::first-line` | Styles the first line |
| `::selection` | Styles selected text |
| `::placeholder` | Styles input placeholder text |
| `::marker` | Styles list markers |
| `::file-selector-button` | Styles file input button |

### Example

```css
.box::before {
    content: "Hello";
    color: red;
}

input::placeholder {
    color: gray;
}
```

---

# 18. CSS UNITS

Units define sizes, distances, and dimensions.

| Unit | Description | Example |
|---|---|---|
| `px` | Pixels | `width: 200px;` |
| `%` | Percentage relative to a relevant parent or reference | `width: 50%;` |
| `em` | Relative to the element's font size (inherited values can affect calculations) | `font-size: 2em;` |
| `rem` | Relative to the root element's font size | `font-size: 2rem;` |
| `vw` | 1% of viewport width | `width: 50vw;` |
| `vh` | 1% of viewport height | `height: 100vh;` |
| `dvh` | 1% of dynamic viewport height | `height: 100dvh;` |
| `svh` | 1% of small viewport height | `height: 100svh;` |
| `lvh` | 1% of large viewport height | `height: 100lvh;` |
| `vmin` | 1% of smaller viewport dimension | `width: 50vmin;` |
| `vmax` | 1% of larger viewport dimension | `width: 50vmax;` |
| `fr` | Fraction of available grid space | `grid-template-columns: 1fr 2fr;` |
| `ch` | Based on the width of the "0" glyph | `width: 40ch;` |
| `ex` | Based on the x-height of the font | `width: 10ex;` |
| `cm` | Centimeters | `width: 5cm;` |
| `mm` | Millimeters | `width: 10mm;` |
| `in` | Inches | `width: 2in;` |
| `pt` | Points | `font-size: 12pt;` |

---

# 19. CSS FUNCTIONS

CSS functions calculate or generate values.

| Function | Description | Example |
|---|---|---|
| `calc()` | Performs calculations | `width: calc(100% - 20px);` |
| `min()` | Returns the smallest value | `width: min(100%, 500px);` |
| `max()` | Returns the largest value | `width: max(50%, 300px);` |
| `clamp()` | Sets minimum, preferred, and maximum values | `font-size: clamp(16px, 3vw, 32px);` |
| `var()` | Uses a CSS custom property | `color: var(--primary-color);` |
| `url()` | References a resource | `background-image: url("bg.jpg");` |
| `rgb()` | Defines RGB color | `color: rgb(255, 0, 0);` |
| `rgba()` | Defines RGB color with alpha | `color: rgba(0, 0, 0, 0.5);` |
| `hsl()` | Defines HSL color | `color: hsl(240, 100%, 50%);` |
| `hsla()` | Defines HSL color with alpha | `color: hsla(240, 100%, 50%, 0.5);` |
| `linear-gradient()` | Creates a linear gradient | `background: linear-gradient(red, blue);` |
| `radial-gradient()` | Creates a radial gradient | `background: radial-gradient(red, blue);` |
| `repeat()` | Repeats grid track definitions | `grid-template-columns: repeat(3, 1fr);` |
| `minmax()` | Sets minimum and maximum grid track sizes | `grid-template-columns: minmax(200px, 1fr);` |

---

# 20. CSS CUSTOM PROPERTIES (VARIABLES)

CSS variables help reuse values throughout a stylesheet.

### Declaration

```css
:root {
    --primary-color: #6c5ce7;
    --primary-hover: #5645d6;

    --background-color: #ffffff;
    --secondary-background: #f7f7fb;

    --text-color: #222222;
    --muted-text: #777777;

    --border-color: #e5e5e5;

    --font-family: Arial, Helvetica, sans-serif;
}
```

### Usage

```css
button {
    background-color: var(--primary-color);
    color: white;
    font-family: var(--font-family);
}

button:hover {
    background-color: var(--primary-hover);
}
```

---

# 21. IMPORTANT CSS SHORTHAND PROPERTIES

Shorthand properties allow multiple related values to be written in one declaration.

| Property | Description | Example |
|---|---|---|
| `margin` | Sets all margins | `margin: 10px 20px;` |
| `padding` | Sets all padding | `padding: 10px 20px;` |
| `border` | Sets border width, style, and color | `border: 1px solid black;` |
| `background` | Sets background properties | `background: white;` |
| `font` | Sets multiple font properties | `font: bold 16px Arial;` |
| `flex` | Sets flex grow, shrink, and basis | `flex: 1;` |
| `flex-flow` | Sets flex direction and wrapping | `flex-flow: row wrap;` |
| `gap` | Sets row and column gaps | `gap: 10px 20px;` |
| `transition` | Sets transition properties | `transition: all 0.3s ease;` |
| `animation` | Sets animation properties | `animation: move 2s infinite;` |
| `outline` | Sets outline properties | `outline: 2px solid blue;` |
| `list-style` | Sets list styling | `list-style: none;` |

---

# 22. MOST IMPORTANT CSS PROPERTIES TO MASTER

Recommended learning priority for frontend development.

| Priority | Properties |
|---|---|
| Essential | `color`, `background-color`, `font-size`, `font-family` |
| Essential | `width`, `height`, `max-width`, `min-height` |
| Essential | `margin`, `padding`, `border`, `box-sizing` |
| Essential | `display`, `position`, `z-index` |
| Essential | `flex`, `justify-content`, `align-items`, `gap` |
| Essential | `grid-template-columns`, `grid-template-rows` |
| Essential | `border-radius`, `box-shadow` |
| Important | `overflow`, `object-fit`, `aspect-ratio` |
| Important | `transition`, `transform`, `opacity` |
| Important | `@media`, `clamp()`, `min()`, `max()` |
| Advanced | `animation`, `filter`, `clip-path` |
| Advanced | `perspective`, `transform-style` |
| Advanced | `scroll-snap-type`, `container queries` |

---

# 23. RECOMMENDED CSS LEARNING ORDER

Learn CSS in this order to build a strong foundation.

1. CSS Syntax and Selectors
2. Colors and Backgrounds
3. Text and Typography
4. Box Model
5. Width, Height, Margin, and Padding
6. Display Properties
7. Flexbox
8. CSS Grid
9. Positioning
10. Borders, Shadows, and Rounded Corners
11. Images and Object Fit
12. Pseudo-classes and Pseudo-elements
13. Responsive Design and Media Queries
14. Transitions and Transforms
15. Animations
16. Advanced CSS Functions
17. CSS Variables
18. CSS Architecture and Code Organization

---

# FINAL NOTE

Do not try to memorize every CSS property.

For each property, understand:

1. WHAT does it do?
2. WHY do we need it?
3. WHEN should we use it?
4. HOW does it work?
5. WHAT problem does it solve?

The goal is not to memorize CSS.

The goal is to understand CSS well enough to design any user interface independently.