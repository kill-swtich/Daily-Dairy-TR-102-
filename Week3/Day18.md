# Day 18 – JavaScript and DOM Practice Review

**Date:** 11 July 2026 (Saturday)

## 1. Topics Covered

- Reviewing variables and arrays
- Using a loop with a list of values
- Selecting a page element
- Creating an element with JavaScript
- Adding text safely with `textContent`
- Connecting JavaScript logic to page content

## 2. Concepts Learned

This review connects JavaScript values with the DOM. An array can hold several related values, such as a list of topics. A loop can visit each item, and DOM methods can create a matching page element. The example below expects an HTML document containing `<ul id="topic-list"></ul>` and a script that runs after that element is loaded:

```js
const topics = ["HTML", "CSS", "JavaScript"];
const list = document.getElementById("topic-list");

topics.forEach((topic) => {
  const item = document.createElement("li");
  item.textContent = topic;
  list.appendChild(item);
});
```

The `forEach` method runs a function once for each array item. `document.createElement` makes a new list item, and `appendChild` places it inside the list. `textContent` treats the value as text, which is a clear choice when inserting ordinary labels.

This list is not saved anywhere, so it disappears when the page is refreshed.

When code does not work, check that the page element's ID matches the selector and that the script runs after the element exists. The browser console can show useful error messages.

## 3. Practical Work

- Made an unordered list with an ID and filled it from a JavaScript array
- Replaced the example topics with my own three items
- Added a button that appends one more list item
- Checked the console when the list did not show up

## 4. Learning Outcome

I combined arrays, loops and DOM methods to build a list on the page. I also learned to check IDs and script position when something does not show up.

---

[← Back to index](../README.md)
