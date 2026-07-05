# Day 08 – Introduction to CSS

**Date:** 30 June 2026 (Tuesday)

## 1. Topics Covered

- Purpose of CSS
- Relationship between HTML and CSS
- CSS rules and declarations
- Inline, internal, and external styles
- Linking an external stylesheet
- Basic colors and text styling

## 2. Concepts Learned

**CSS** means Cascading Style Sheets. It describes how HTML content should look, including its color, font, spacing, and layout. HTML gives a heading its meaning; CSS can make that heading larger or give it a color.

A CSS rule has a **selector** and a declaration block. The selector chooses which HTML elements to style, and each declaration pairs a property with a value:

```css
h1 {
  color: navy;
  font-size: 2rem;
}
```

Here, `h1` is the selector, `color` and `font-size` are properties, and `navy` and `2rem` are values. Each declaration ends with a semicolon, and braces surround the declarations.

Styles can be added inline on an HTML element, inside a `<style>` element, or in a separate `.css` file. An external stylesheet is often a good choice for a beginner project because it keeps page content and styling in separate files. The HTML document connects to it with a link in its head:

```html
<link rel="stylesheet" href="styles.css">
```

The path in `href` must point to the stylesheet's actual location. If the file is in the same folder as the HTML file, the short filename works. CSS only applies when the browser can find and read the stylesheet.

Other properties like `background-color` and `text-align` change the background and the alignment. It is best to change one thing at a time and check it in the browser.

## 3. Practical Work

- Created `styles.css` and linked it to an HTML page
- Changed the page background and the main heading colour
- Set a font family and line height for paragraphs
- Changed one CSS value at a time and checked the result in the browser

## 4. Learning Outcome

I understood that HTML is for content and CSS is for styling. I can write a basic CSS rule, and I know the three ways to add CSS. I started using an external stylesheet.

---

[← Back to index](../README.md)
