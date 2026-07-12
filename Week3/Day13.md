# Day 13 – Introduction to JavaScript

**Date:** 6 July 2026 (Monday)

## 1. Topics Covered

- Purpose of JavaScript
- JavaScript in the browser
- Connecting a script to an HTML page
- Statements and expressions
- Console output
- Basic interaction idea

## 2. Concepts Learned

**JavaScript** is a programming language that can add behavior to a webpage. HTML describes elements and CSS styles them; JavaScript can respond when a button is clicked, calculate a value, or update visible content. JavaScript can also run outside the browser, which will be introduced later with Node.js.

A browser can load JavaScript from a separate file. A script tag with `src` points to that file:

```html
<script src="script.js"></script>
```

Placing this tag near the end of the body is a simple beginner pattern because the page elements appear before the script runs. The script file can contain JavaScript statements. A **statement** is an instruction, and an **expression** is a piece of code that produces a value.

The browser's developer console is useful for trying code and viewing messages. For example:

```js
console.log("Hello from JavaScript");
```

`console.log` writes a value to the console; it does not display a message in the page itself. Browser developer tools also show errors that can point to spelling or syntax problems.

JavaScript can use the Document Object Model, or **DOM**, to access page elements. The DOM is a browser-provided representation of the HTML document. We will use it later to update text on the page.

## 3. Practical Work

- Created `script.js` and linked it to an HTML page
- Printed a greeting and a number with `console.log`
- Opened the browser console and found the output
- Changed the message and reloaded to confirm the new script loaded

## 4. Learning Outcome

I learned what JavaScript is used for and how to connect a script file to a page. I used `console.log` to see output and got a basic idea of what the DOM is.

---

[← Back to index](../README.md)
