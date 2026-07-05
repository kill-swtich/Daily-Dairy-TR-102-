# Day 11 – CSS Colors, Typography and Readability

**Date:** 3 July 2026 (Friday)

## 1. Topics Covered

- Text and background colors
- Font family and size
- Font weight and line height
- Text alignment
- Contrast and readable choices
- Reusing styles for a consistent page

## 2. Concepts Learned

CSS properties can make text easier to read and help distinguish parts of a page. The `color` property sets text color, and `background-color` sets an element's background. A page should keep enough contrast between the text and its background so that the words are clear.

Typography refers to how text is presented. `font-family` chooses a typeface, `font-size` sets the size, and `font-weight` changes how bold the text appears. The `line-height` property sets the height of each line and can give paragraphs more breathing room. A simple rule might look like this:

```css
body {
  font-family: Arial, sans-serif;
  line-height: 1.5;
  color: #222;
}

h1 {
  color: navy;
  text-align: center;
}
```

The value `sans-serif` is a fallback family in case the browser does not have the first font available. A relative font size such as `1.5rem` can scale based on the root text size.

Text alignment can be useful for headings, but long paragraphs are usually easier to read when their text is not centered. Reusing the same color and spacing choices for similar elements also avoids a page where every part looks unrelated.

## 3. Practical Work

- Chose a font family and line height for a sample page
- Styled a heading with colour and alignment
- Compared two background and text colour combinations
- Reused the same styles on similar sections

## 4. Learning Outcome

I can now set colour, font, size, weight and line height. I learned that contrast matters for readability and that a few consistent styles make a page look neat.

---

[← Back to index](../README.md)
