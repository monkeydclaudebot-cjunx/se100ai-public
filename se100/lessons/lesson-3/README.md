# Lesson 3: Modern Frameworks & Full-Stack Architecture

**SE100: AI-Assisted Web Development**
**Duration**: 3 hours + 15 minute break

---

## Learning Outcomes

1. Scaffold Next.js applications and port HTML/CSS/JS into React components
2. Read React code and explain common hooks (useState, useEffect)
3. Understand component-based architecture

---

## Table of Contents

1. [React & Next.js: Modern Web Architecture](#1-react--next-js-modern-web-architecture)
2. [Components: Building Blocks of React](#2-components-building-blocks-of-react)
3. [React Hooks: useState and useEffect](#3-react-hooks-usestate-and-useeffect)
4. [Porting HTML/CSS to React](#4-porting-htmlcss-to-react)
5. [Break](#5-break)
6. [Hands-On: Build React App with AI](#6-hands-on-build-react-app-with-ai)
7. [Assignment Overview](#7-assignment-overview)
8. [Summary](#8-summary)

---

## 1. React & Next.js: Modern Web Architecture

**Time**: 30 minutes

### 1.1 What is React?

**React** is a JavaScript library for building user interfaces using **components**.

**Traditional HTML/CSS Approach**:
```html
<!-- Everything in one file -->
<div class="container">
  <header>...</header>
  <main>...</main>
  <footer>...</footer>
</div>
```

**React Component Approach**:
```jsx
<Container>
  <Header />
  <Main />
  <Footer />
</Container>
```

**Benefits**:
- **Reusable**: Build once, use everywhere
- **Modular**: Each component is self-contained
- **Maintainable**: Easy to update specific parts

### 1.2 What is Next.js?

**Next.js** is a framework built on React that provides:
- **File-based routing**: File = Route
- **Server-side rendering**: Faster page loads
- **API routes**: Build backend endpoints
- **Zero config**: Works out of the box

**Next.js vs React**:

| Feature | React | Next.js |
|---------|-------|---------|
| Routing | Manual (React Router) | File-based (automatic) |
| SEO | Poor (client-side only) | Excellent (server-side) |
| Setup | Complex config | Zero config |
| Best for | SPAs | Full-stack apps |

### 1.3 Next.js File Structure

```
my-app/
├── app/
│   ├── layout.tsx       # Root layout (applies to all pages)
│   ├── page.tsx         # Home page (/)
│   ├── about/
│   │   └── page.tsx     # About page (/about)
│   └── api/
│       └── hello/
│           └── route.ts # API endpoint (/api/hello)
├── components/
│   ├── Header.tsx       # Reusable header
│   └── Footer.tsx       # Reusable footer
└── public/              # Static assets (images, etc.)
```

**Key Rule**: In Next.js App Router, `page.tsx` = route

---

## 2. Components: Building Blocks of React

**Time**: 35 minutes

### 2.1 What is a Component?

A **component** is a reusable piece of UI. Think of it like a LEGO brick.

**Example**: Button Component
```jsx
function Button({ text, onClick }) {
  return <button onClick={onClick}>{text}</button>;
}

// Use it:
<Button text="Click Me" onClick={() => alert('Hi!')} />
<Button text="Submit" onClick={handleSubmit} />
```

### 2.2 Component Structure

**Anatomy of a Component**:

```jsx
// 1. Function declaration
function Greeting(props) {
  // 2. props = data passed in
  const name = props.name;
  
  // 3. Return JSX (HTML-like syntax)
  return (
    <div className="greeting">
      <h1>Hello, {name}!</h1>
    </div>
  );
}

// Or destructured props (modern):
function Greeting({ name }) {
  return (
    <div className="greeting">
      <h1>Hello, {name}!</h1>
    </div>
  );
}
```

### 2.3 JSX: HTML in JavaScript

**JSX** lets you write HTML-like code inside JavaScript.

```jsx
const element = <h1>Hello, world!</h1>;
```

**JSX Rules**:
1. **Single parent element**: Must wrap in one `<div>` or `<>...</>`
2. **className** instead of `class`: `className="container"`
3. **camelCase properties**: `backgroundColor` not `background-color`
4. **Curly braces for JS**: `{variable}` inserts JavaScript values

```jsx
function Card({ title, description }) {
  return (
    <div className="card">
      <h2 className="card-title">{title}</h2>
      <p className="card-description">{description}</p>
    </div>
  );
}
```

### 2.4 Glass Box Exercise: Reading React Components

**Exercise**: Predict what this renders:

```jsx
function UserProfile({ firstName, lastName, isAdmin }) {
  return (
    <div className="profile">
      <h1>{firstName} {lastName}</h1>
      {isAdmin && <p>Administrator</p>}
    </div>
  );
}

// Used as:
<UserProfile firstName="John" lastName="Doe" isAdmin={true} />
```

**Prediction**:
- What will the heading show?
- Will "Administrator" appear?

<details>
<summary>Answer</summary>

**Output**:
```html
<div class="profile">
  <h1>John Doe</h1>
  <p>Administrator</p>
</div>
```

**Explanation**:
- `{firstName} {lastName}` → "John Doe"
- `{isAdmin && <p>Administrator</p>}` → Conditionally render (if true, show it)

</details>

---

## 3. React Hooks: useState and useEffect

**Time**: 40 minutes

### 3.1 What are Hooks?

**Hooks** let React components use state (data that changes) and lifecycle effects.

**Common Hooks**:
- `useState` - Manage changing data
- `useEffect` - Run code when things change
- `useContext` - Share data across components
- `useRef` - Access DOM elements directly

### 3.2 useState: Managing State

**State** = data that changes over time (counter, input value, etc.)

```jsx
import { useState } from 'react';

function Counter() {
  // Declare state variable 'count' with initial value 0
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

**Anatomy of useState**:
```jsx
const [count, setCount] = useState(0);
//     ↓        ↓            ↓        ↓
//  variable  function   initial   initial
//  (read)    (update)    value    value
```

**Multiple State Variables**:
```jsx
function Form() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [subscribed, setSubscribed] = useState(false);
  
  return (
    // ... form inputs using these states
  );
}
```

### 3.3 useEffect: Side Effects

**useEffect** runs code when component renders or when specific values change.

**Common uses**:
- Fetch data from API
- Set up event listeners
- Update document title
- Clean up resources

**Basic useEffect**:
```jsx
import { useEffect, useState } from 'react';

function Clock() {
  const [time, setTime] = useState(new Date());
  
  // Run this effect once on mount
  useEffect(() => {
    const timer = setInterval(() => {
      setTime(new Date());
    }, 1000);
    
    // Cleanup: Clear interval on unmount
    return () => clearInterval(timer);
  }, []); // Empty dependency array = run once
  
  return <h1>Current time: {time.toLocaleTimeString()}</h1>;
}
```

**Anatomy of useEffect**:
```jsx
useEffect(() => {
  // Effect: What to do
  return () => {
    // Cleanup: What to undo
  };
}, [dependency]); // When to run
```

### 3.4 Dependency Arrays

**Control when useEffect runs**:

```jsx
// 1. Run every render
useEffect(() => {
  console.log('Every render');
});

// 2. Run once on mount
useEffect(() => {
  console.log('Once on mount');
}, []);

// 3. Run when 'count' changes
useEffect(() => {
  console.log('Count changed:', count);
}, [count]);
```

### 3.5 Glass Box Exercise: Reading Hooks

**Exercise**: What will this component do?

```jsx
function ToggleButton() {
  const [isOn, setIsOn] = useState(false);
  
  useEffect(() => {
    document.title = isOn ? 'ON' : 'OFF';
  }, [isOn]);
  
  return (
    <button onClick={() => setIsOn(!isOn)}>
      {isOn ? 'Turn OFF' : 'Turn ON'}
    </button>
  );
}
```

**Prediction**:
- What's the initial button text?
- What happens when you click?
- What's the document title initially? After click?

<details>
<summary>Answer</summary>

**Initial State**:
- Button text: "Turn ON"
- Document title: "OFF"

**After Click**:
- Button text: "Turn OFF"
- Document title: "ON"
- `useEffect` runs because `isOn` changed

**Explanation**:
- `useState(false)` → Initial state is `false` (off)
- Click → `setIsOn(!isOn)` → Flips to `true` (on)
- `useEffect` dependency `[isOn]` → Runs when `isOn` changes
- Updates document title based on `isOn` value

</details>

---

## 4. Porting HTML/CSS to React

**Time**: 30 minutes

### 4.1 Porting Strategy

**Step 1**: Identify components in your HTML
**Step 2**: Create component files
**Step 3**: Convert HTML to JSX
**Step 4**: Extract CSS to modules or styled-jsx
**Step 5**: Add state with useState where needed

### 4.2 Example: Porting a Card Component

**Original HTML**:
```html
<div class="card">
  <img src="photo.jpg" alt="Card image" class="card-image">
  <h3 class="card-title">Card Title</h3>
  <p class="card-description">Card description goes here.</p>
  <button class="card-button">Learn More</button>
</div>
```

**React Component**:
```jsx
// components/Card.tsx
function Card({ title, description, imageUrl, buttonText }) {
  return (
    <div className="card">
      <img src={imageUrl} alt={title} className="card-image" />
      <h3 className="card-title">{title}</h3>
      <p className="card-description">{description}</p>
      <button className="card-button">{buttonText}</button>
    </div>
  );
}

export default Card;
```

**Usage**:
```jsx
import Card from './components/Card';

function Page() {
  return (
    <Card
      title="My Card"
      description="This is a card component"
      imageUrl="/photo.jpg"
      buttonText="Learn More"
    />
  );
}
```

### 4.3 Converting CSS Classes

**Before** (HTML):
```html
<div class="container">
```

**After** (React):
```jsx
<div className="container">  {/* Note: className, not class */}
```

---

## 5. Break

**Time**: 15 minutes

---

## 6. Hands-On: Build React App with AI

**Time**: 25 minutes

### Activity: Port Your Lesson 1 Landing Page to Next.js

**Step 1**: Create Next.js app
```bash
npx create-next-app@latest my-landing-page
cd my-landing-page
npm run dev
```

**Step 2**: Open in AI IDE (Cursor/Zed)

**Step 3**: Prompt AI
```
"Port this HTML landing page to Next.js components:
[paste your Lesson 1 HTML]

Requirements:
1. Create components: Header, Hero, Features, Footer
2. Use app/page.tsx as main page
3. Convert CSS to CSS modules or Tailwind
4. Make components reusable with props
```

**Step 4**: Review generated code
- Can you identify the components?
- Where is the state (if any)?
- How are props passed?

---

## 7. Assignment Overview

### Assignment 3: Build React Component with AI

**Task**: Create a React component for a product card.

**Requirements**:
1. Component props: name, price, image, description
2. Include "Add to Cart" button
3. useState for cart count
4. CSS module for styling
5. AI-generated code with explanation

**Deliverables**:
- `ProductCard.tsx` - Component file
- `ProductCard.module.css` - Styles
- `explanation.md` - How it works

---

## 8. Summary

### Today We Learned

✅ **React & Next.js**:
- Component-based architecture
- File-based routing
- App Router structure

✅ **Components**:
- Function components
- Props (data passing)
- JSX syntax

✅ **Hooks**:
- `useState` - Manage changing data
- `useEffect` - Side effects
- Dependency arrays

✅ **Porting**:
- HTML → JSX conversion
- Component extraction
- Props for reusability

### Next Lesson: SSR vs CSR & APIs

In **Lesson 4**, you will:
- Understand Server-Side vs Client-Side Rendering
- Learn about APIs and JSON
- Integrate external data
- Debug end-to-end with AI

### Preparation

- [ ] Complete Assignment 3
- [ ] Practice reading React components
- [ ] Review useState and useEffect

---

**End of Lesson 3** 🚀
