# Day 07 – HTML Navigation, Lists and Page Content

**Date:** 29 June 2026 (Monday)

## 1. Topics Covered

- Navigation links within a page
- Link targets using element IDs
- Relative links between local pages
- Ordered and unordered lists
- Organizing a simple multi-section page
- Checking a page's content structure

## 2. Concepts Learned

Navigation helps a reader move through a page or between related pages. A link can point to an element on the same page by using its `id` after a `#` symbol. The ID in the destination and the value in the link must match:

```html
<nav>
  <a href="#topics">Topics</a>
</nav>
<main>
  <h2 id="topics">Topics</h2>
  <p>HTML page content goes here.</p>
</main>
```

The browser can move to the element with that ID when the link is selected. For links between local files, a relative file path can be used, such as `href="contact.html"`. Use link text that describes the section or page instead of vague text.

Lists group related content. An unordered list (`<ul>`) is useful when the order is not important, while an ordered list (`<ol>`) represents a sequence. Each list item belongs in an `<li>` element. For example, a set of learning topics can be shown as an unordered list, and steps in a process can be ordered.

Heading levels should follow the content hierarchy, not just the default size. Before finishing a page, check that every link points to an existing target and every list item is inside its list.

## 3. Practical Work

- Made a two-section page and linked to the second section from the nav
- Added a relative link to another page in the same folder
- Made an unordered list of topics and an ordered list of steps
- Checked that every target ID exists and is unique

## 4. Learning Outcome

I learned to link to a section of the same page using an ID, and to link to another local file. I also understood when to use ordered and unordered lists. My pages are now easier to move around in.

---

[← Back to index](../README.md)
