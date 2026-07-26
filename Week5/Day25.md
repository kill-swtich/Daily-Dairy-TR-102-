# Day 25 – Introduction to Node.js and Express.js

**Date:** 20 July 2026 (Monday)

## 1. Topics Covered

- What Node.js is
- Running JavaScript outside the browser
- Running a file with `node`
- What Express.js is
- Routes and the request / response objects
- Sending text and JSON from a route

## 2. Concepts Learned

**Node.js** lets us run JavaScript outside the browser. A browser has things like `document`, but Node.js does not, because it has no page. It is mostly used to write the backend (server side) in JavaScript.

If Node.js is installed, a JavaScript file can be run from the terminal:

```bash
node app.js
```

**Express.js** is a framework that works on top of Node.js and makes it easy to create server routes. A **route** connects a path and an HTTP method to a function that handles the request. The request object has the incoming data and the response object is used to send the reply. Express is installed with npm:

```bash
npm init -y
npm install express
```

A small Express server:

```js
const express = require("express");
const app = express();

app.get("/", (request, response) => {
  response.send("Hello from Express");
});

app.get("/api/message", (request, response) => {
  response.json({ message: "Hello" });
});

app.listen(3000);
```

After running `node server.js`, opening `http://localhost:3000` in the browser shows the text. The second route sends **JSON**, which is the common format used between a frontend and a backend.

## 3. Practical Work

- Ran a JavaScript file using Node.js and checked the console output
- Installed Express with npm in a new folder
- Made a server with a `/` route and a `/about` route
- Changed one route to send a small JSON object and opened it in the browser

## 4. Learning Outcome

I understood that Node.js runs JavaScript outside the browser and that Express makes it easy to create routes. I started a local server and opened its routes in the browser. I also saw what a JSON response looks like.

---

[← Back to index](../README.md)
