# Sass Mixins Essentials

A concise front-end styling project that demonstrates how to build reusable and maintainable Sass mixins for common UI patterns.

## Overview

This project focuses on writing clean Sass by abstracting repeated CSS rules into mixins. The current implementation includes:

- A reset mixin for unordered lists
- A parameterized border-radius mixin for reusable component styling
- Example usage on `ul` and `.button` selectors

The goal is to promote consistency, reduce duplication, and keep styles easy to scale as the codebase grows.

## Tech Stack

- Sass (SCSS syntax)
- CSS3

## Project Structure

```text
Variables_Sass/
|- README.md
`- styles.scss
```

## Implemented Mixins

### 1. `reset-list`

Removes default list spacing and bullets.

```scss
@mixin reset-list {
	margin: 0;
	padding: 0;
	list-style: none;
}
```

### 2. `border-radius($radius)`

Applies a configurable border radius with vendor-prefixed compatibility.

```scss
@mixin border-radius($radius) {
	-webkit-border-radius: $radius;
		 -moz-border-radius: $radius;
					border-radius: $radius;
}
```

## Usage in the Codebase

```scss
ul {
	@include reset-list;
}

.button {
	@include border-radius(10px);
}
```

## Getting Started

### Prerequisites

- Node.js and npm installed
- Sass CLI installed globally or used through `npx`

### Compile SCSS to CSS

```bash
npx sass styles.scss styles.css
```

### Watch for Changes

```bash
npx sass --watch styles.scss:styles.css
```

## Why This Approach

- Improves maintainability by centralizing repeated style logic
- Increases consistency across UI components
- Speeds up development when creating new styled elements

## Recommended Next Steps

- Split reusable mixins into partials (for example, `_mixins.scss`)
- Introduce variables for spacing, radii, and colors
- Add additional mixins for typography, breakpoints, and flex/grid utilities

## License

This project is for educational use.
