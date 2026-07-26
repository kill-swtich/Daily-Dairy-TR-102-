# Day 27 – REST APIs, Data Flow and MERN Overview

**Date:** 22 July 2026 (Wednesday)

## 1. Topics Covered

- What an API is
- REST API and HTTP methods
- Request, response and status code
- How a frontend gets data using `fetch`
- Meaning of MERN
- Data flow between React, Express and MongoDB
- Revision of the whole training

## 2. Concepts Learned

An **API** is a set of URLs on the backend that the frontend can send requests to. In a **REST API**, each URL stands for some data (like notes) and the HTTP method tells what to do with it:

| Method | Example path | Use |
|---|---|---|
| `GET` | `/api/notes` | Read notes |
| `POST` | `/api/notes` | Create a note |
| `PATCH` | `/api/notes/1` | Update a note |
| `DELETE` | `/api/notes/1` | Delete a note |

The server sends back a response, usually in JSON, along with a **status code**. For example `200` means success and `404` means not found.

From the frontend, data can be requested using `fetch`:

```js
fetch("/api/notes")
  .then((response) => response.json())
  .then((notes) => console.log(notes));
```

This only works when a backend with that route is running.

**MERN** stands for MongoDB, Express.js, React and Node.js. React makes the user interface, Node.js and Express make the backend, and MongoDB stores the data. The flow is:

```text
React page -> request -> Express route -> MongoDB
React page <- response <- Express route <- MongoDB
```

Over the last five weeks we went from HTML and CSS to JavaScript, then React, and finally a basic idea of the backend and database. Everything in this diary is at a beginner level.

## 3. Practical Work

- Wrote the method and path for listing and adding books
- Wrote a sample JSON for two notes with the same fields
- Drew the flow from a React form to Express and MongoDB and back
- Revised one example each from HTML, CSS, JavaScript and React

## 4. Learning Outcome

I understood how a REST API works with HTTP methods, JSON and status codes, and how React, Express and MongoDB are connected in the MERN stack. I also revised the full training, from HTML to the basics of the backend.

---

[← Back to index](../README.md)
