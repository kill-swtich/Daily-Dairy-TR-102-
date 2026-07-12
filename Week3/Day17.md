# Day 17 – DOM Manipulation and JavaScript Events

**Date:** 10 July 2026 (Friday)

## 1. Topics Covered

- The Document Object Model
- Selecting an element by ID
- Changing text content
- Browser events
- Event listeners
- Responding to a button click

## 2. Concepts Learned

The **Document Object Model (DOM)** is the browser's structured representation of an HTML page. JavaScript can use DOM methods to find elements and update them. For example, `document.getElementById` selects an element whose `id` matches the value provided.

An event is something that happens in the browser, such as a click or a key press. An **event listener** waits for a chosen event and runs a function when it occurs. The following page and script demonstrate a simple click response:

```html
<p id="message">Waiting for a click.</p>
<button id="hello-button" type="button">Say hello</button>
<script src="script.js"></script>
```

```js
const button = document.getElementById("hello-button");
const message = document.getElementById("message");

button.addEventListener("click", function () {
  message.textContent = "Hello!";
});
```

The IDs in the HTML need to match the strings in the script. `textContent` changes the text inside an element without treating it as HTML markup. Loading the script after the elements, as shown, makes it more likely that the elements already exist when JavaScript selects them.

Events let a page respond to people rather than remain static. The same pattern can be used for a button, while form submission and keyboard actions introduce additional details. Keep event handlers small so that their purpose is clear.

## 3. Practical Work

- Made a page with a paragraph and a button, each with its own ID
- Changed the paragraph text on button click using an event listener
- Added a second button that changes a heading
- Used a wrong ID on purpose and checked the console error

## 4. Learning Outcome

I learned that the DOM lets JavaScript change the page. I selected an element by ID, changed its text and used an event listener on a button. This was my first interactive feature.

---

[← Back to index](../README.md)
