# Day 04 – HTML Elements and Basic Structure

**Date:** 25 June 2026 (Thursday)

## 1. Topics Covered

- Standard HTML document structure
- Doctype declaration
- The `html`, `head`, and `body` elements
- Page title and metadata
- Semantic elements for page regions
- Lists and properly nested content

## 2. Concepts Learned

A complete HTML page begins with a document declaration and contains a root `<html>` element. The `<head>` holds information about the document, while the `<body>` contains content that appears in the page. A basic document looks like this:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Learning Page</title>
  </head>
  <body>
    <h1>Welcome</h1>
    <p>This page has a basic HTML structure.</p>
  </body>
</html>
```

The doctype tells the browser to use modern HTML rules. The `lang` attribute identifies the page language. Character encoding helps the browser display text correctly, and the viewport setting helps the page fit different screen widths. The `<title>` appears in the browser tab and helps identify the page.

HTML also has **semantic elements**, which describe the purpose of a page region. Examples include `<header>` for introductory content, `<nav>` for navigation links, `<main>` for the primary content, and `<footer>` for closing information. A semantic element is more meaningful than using a generic container for everything.

Lists are useful for grouped information. An unordered list uses `<ul>` with `<li>` items; an ordered list uses `<ol>`. Elements should be nested and closed in a clear order. Indentation does not change how HTML works, but it makes errors easier to spot when reading a document.

## 3. Practical Work

- Created a complete HTML document with doctype, head and body
- Gave the page a title and set the language to English
- Added header, nav, main and footer regions with sample content
- Added one unordered list and one ordered list

## 4. Learning Outcome

I can write the basic structure of an HTML page and I know what goes in the head and what goes in the body. I also used semantic tags like header, nav, main and footer, and made lists.

---

[← Back to index](../README.md)
