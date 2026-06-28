# Day 05 – HTML Forms, Tables and Basic Webpage Practice

**Date:** 26 June 2026 (Friday)

## 1. Topics Covered

- Purpose of an HTML form
- Labels and common form controls
- Input types and placeholders
- Basic table structure
- Table headers and data cells
- Combining page structure with form and table content

## 2. Concepts Learned

An HTML **form** groups controls that let a person provide information. A label explains what a control is for. Connecting a label to an input with matching `for` and `id` values helps people understand and select the field:

```html
<form>
  <label for="name">Name</label>
  <input id="name" name="name" type="text">
  <button type="submit">Send</button>
</form>
```

The `type` attribute chooses the kind of input, such as text, email, or password. A `name` gives the submitted value a key. A placeholder can show a short hint, but it should not replace a clear label. This form only shows the structure; it does not send the data anywhere yet.

A **table** presents information arranged in rows and columns. Use tables for genuinely tabular data, not as a general page layout tool. The `<table>` element contains rows (`<tr>`); header cells use `<th>` and regular data cells use `<td>`. For example:

```html
<table>
  <tr><th>Subject</th><th>Hours</th></tr>
  <tr><td>HTML</td><td>2</td></tr>
</table>
```

Forms and tables should be placed within a sensible page structure, such as the `<main>` element. A well-labeled form is easier to use, while clear headers help readers understand table data.

## 3. Practical Work

- Made a contact form with name and email fields, labels and a submit button
- Added a select menu and a textarea
- Made a small table of three topics with study hours
- Put the form and table in one page with a heading and main section

## 4. Learning Outcome

I can now make a simple form with labels and inputs, and a table with headers and data cells. I also learned that HTML only makes the structure, it does not send the form data by itself.

---

[← Back to index](../README.md)
