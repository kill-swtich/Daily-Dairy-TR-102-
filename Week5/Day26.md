# Day 26 – Introduction to MongoDB and CRUD

**Date:** 21 July 2026 (Tuesday)

## 1. Topics Covered

- Why a database is needed
- What MongoDB is
- Database, collection and document
- Fields and values
- Meaning of CRUD
- How the backend uses the database

## 2. Concepts Learned

A **database** stores data so that it is still there after the page is closed or refreshed. For example, a notes app needs to keep the notes saved. Data that is only inside JavaScript variables is lost on refresh.

**MongoDB** is a database that stores data as documents. A **collection** is a group of similar documents (like a collection of notes), and a **document** is one record made of fields and values. A document looks a lot like a JavaScript object:

```js
{
  title: "First note",
  text: "Revise HTML tags",
  completed: false
}
```

The browser does not talk to the database directly. The backend talks to MongoDB and sends the needed data to the frontend. This also keeps the database details hidden from the user.

**CRUD** means the four basic things we do with data: **Create**, **Read**, **Update** and **Delete**. In a notes app, creating adds a new note, reading shows the notes, updating edits a note and deleting removes it. Almost every app uses these four actions.

## 3. Practical Work

- Planned a database for a simple reading list with one collection
- Wrote two example documents with title and author fields
- Added a boolean field to show whether a book is read
- Gave one example of each CRUD action for the reading list

## 4. Learning Outcome

I understood why an app needs a database and how MongoDB stores data in collections and documents. I also learned what CRUD means and that the backend sits between the frontend and the database.

---

[← Back to index](../README.md)
