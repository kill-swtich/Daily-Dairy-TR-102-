# Day 06 – HTML Links, Images and Semantic Content

**Date:** 27 June 2026 (Saturday)

## 1. Topics Covered

- Creating links with the anchor element
- Using relative paths for local pages
- Adding images with the `img` element
- Writing useful alternative text
- Organizing content with semantic elements
- Connecting page regions with clear structure

## 2. Concepts Learned

An HTML link uses the `<a>` element. Its `href` attribute tells the browser where the link should go. A full web address can point to another website, while a **relative path** points to a file near the current page. For example, `href="about.html"` links to a file in the same folder. Link text should describe the destination so readers know what to expect.

An image uses the `<img>` element. The `src` attribute gives the image path, and the `alt` attribute provides a text alternative:

```html
<a href="about.html">Read about this page</a>
<img src="garden.jpg" alt="Yellow flowers in a garden">
```

Alternative text helps when an image cannot be seen or loaded. It should briefly convey the important information in the image; decorative images may use an empty `alt` value.

Semantic elements describe the purpose of page content. `<nav>` groups navigation links, `<main>` identifies the main content, and `<article>` can mark a self-contained piece such as a news item. Using meaningful elements gives the document a clearer outline than using generic containers for every region.

## 3. Practical Work

- Linked one local HTML page to another using a relative path
- Added an image with a proper alt text
- Arranged a sample page with nav, main and an article
- Checked all link texts and alt texts

## 4. Learning Outcome

I can add links and images and I know why alt text and clear link text matter. Relative paths helped me connect my own pages. I also used nav, main and article for a cleaner structure.

---

[← Back to index](../README.md)
