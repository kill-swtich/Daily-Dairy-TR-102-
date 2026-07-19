# Day 23 – Combining Simple React Components

**Date:** 17 July 2026 (Friday)

## 1. Topics Covered

- Breaking a page into small components
- Placing components inside a parent
- Passing data into repeated components
- Keeping component names clear
- Reading a component tree
- Reusing a simple interface pattern

## 2. Concepts Learned

A page can be made from components that each describe a small part of the interface. A parent component can include child components in its JSX. This arrangement is sometimes described as a **component tree**: the page is at the top, and its smaller parts appear beneath it.

For example, a learning page could have a heading component and a reusable card:

```jsx
function PageHeading() {
  return <h1>Learning Notes</h1>;
}

function TopicCard({ title }) {
  return <section><h2>{title}</h2><p>Topic summary</p></section>;
}

function LearningPage() {
  return (
    <main>
      <PageHeading />
      <TopicCard title="HTML" />
      <TopicCard title="CSS" />
    </main>
  );
}
```

`LearningPage` combines the other components, and `TopicCard` receives a title through props. Reusing the card means the page can show different topics without copying the same markup by hand. The component names begin with capital letters, which is the common React convention for custom components.

Small components are easier to understand when each has a clear job. Not every line needs to become a separate component; splitting a page into too many tiny pieces can make it harder to follow. Start with repeated or clearly distinct sections and keep related markup together.

## 3. Practical Work

- Made a page component with a heading and two topic cards
- Passed a different title prop to each card
- Sketched the component tree for a simple profile page
- Decided which parts of a sample page should become components

## 4. Learning Outcome

I combined small components into one page and understood the component tree. Passing different props to the same card saved me from copying markup.

---

[← Back to index](../README.md)
