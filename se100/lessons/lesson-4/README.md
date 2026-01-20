# Lesson 4: SSR vs CSR & API Integration

**SE100: AI-Assisted Web Development**
**Duration**: 3 hours + 15 minute break

---

## Learning Outcomes

1. Understand SSR vs CSR and when to use each
2. Read and write client-side API calls with AI assistance
3. Debug end-to-end using reproduce → isolate → fix → verify loop

---

## Table of Contents

1. [Servers: Why Next.js Has a Server](#1-servers-why-nextjs-has-a-server)
2. [SSR vs CSR: Decision Matrix](#2-ssr-vs-csr-decision-matrix)
3. [APIs: Connecting to External Data](#3-apis-connecting-to-external-data)
4. [Debugging End-to-End](#4-debugging-end-to-end)
5. [Break](#5-break)
6. [Hands-On: Fetch Data with AI](#6-hands-on-fetch-data-with-ai)
7. [Assignment Overview](#7-assignment-overview)
8. [Summary](#8-summary)

---

## 1. Servers: Why Next.js Has a Server

**Time**: 25 minutes

### 1.1 Client-Side Only (React)

Traditional React apps run entirely in the browser:

```
Browser                              Server
  ↓                                    ↓
1. Request HTML                       Sends empty HTML + JS
  ↓
2. Receives mostly empty page
  ↓
3. Downloads JavaScript
  ↓
4. React builds UI
  ↓
5. User sees content
```

**Problem**: Search engines see empty pages (bad for SEO)

### 1.2 Server-Side Rendering (Next.js)

Next.js renders pages on the server first:

```
Browser                              Server
  ↓                                    ↓
1. Request HTML                       Renders React → HTML
  ↓                                    ↓
2. Receives full HTML                 Sends complete HTML
  ↓
3. User sees content immediately
  ↓
4. JavaScript hydrates (adds interactivity)
```

**Benefits**:
- Faster initial load
- Better SEO
- Improved performance on slow devices

---

## 2. SSR vs CSR: Decision Matrix

**Time**: 30 minutes

### 2.1 Client-Side Rendering (CSR)

**How it works**: Browser builds the UI using JavaScript

**Best for**:
- Web applications (dashboards, admin panels)
- Authentication-required pages
- Highly interactive apps
- Real-time data updates

**Examples**: Gmail, Facebook (after login), Twitter

**Pros**:
- Smooth transitions (no page reload)
- Rich interactivity
- Less server load

**Cons**:
- Slower initial load
- Poor SEO (search crawlers see blank page)
- Browser must be JavaScript-enabled

### 2.2 Server-Side Rendering (SSR)

**How it works**: Server builds HTML before sending to browser

**Best for**:
- Marketing pages / landing pages
- E-commerce product pages
- Blogs and content sites
- Public-facing pages needing SEO

**Examples**: E-commerce sites, blogs, documentation

**Pros**:
- Fast initial load
- Great SEO
- Works without JavaScript

**Cons**:
- More server load
- Page transitions can be slower
- State management complexity

### 2.3 Decision Matrix

| Use Case | Recommended | Why |
|----------|-------------|-----|
| Landing page | SSR | SEO, fast load |
| Dashboard | CSR | Interactivity, real-time |
| Blog post | SSR | SEO, social sharing |
| Admin panel | CSR | Authentication, complex UI |
| E-commerce product | SSR | SEO, fast load |
| Shopping cart | CSR | Real-time updates |

---

## 3. APIs: Connecting to External Data

**Time**: 35 minutes

### 3.1 What is an API?

**API** (Application Programming Interface) = Way for apps to talk to each other

**Real-world analogy**: Restaurant
- You (app) = Customer
- Menu (API documentation) = Available options
- Waiter (API) = Takes order to kitchen
- Kitchen (Server) = Prepares data
- Food (Response) = Data returned

### 3.2 REST APIs

**REST** = Common API architecture using HTTP methods

| HTTP Method | Operation | Example |
|-------------|-----------|---------|
| `GET` | Read data | Get all users |
| `POST` | Create data | Create new user |
| `PUT` | Update data | Update user |
| `DELETE` | Delete data | Remove user |

### 3.3 JSON: Data Format

**JSON** (JavaScript Object Notation) = Way to format data

**Example**:
```json
{
  "users": [
    {
      "id": 1,
      "name": "Alice",
      "email": "alice@example.com"
    },
    {
      "id": 2,
      "name": "Bob",
      "email": "bob@example.com"
    }
  ]
}
```

### 3.4 Fetch API: Making Requests

**Basic GET request**:
```javascript
async function getUsers() {
  // Make request
  const response = await fetch('https://api.example.com/users');
  
  // Parse JSON
  const data = await response.json();
  
  // Use data
  console.log(data);
}
```

**POST request**:
```javascript
async function createUser(userData) {
  const response = await fetch('https://api.example.com/users', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(userData),
  });
  
  const data = await response.json();
  return data;
}
```

### 3.5 Using APIs in React Components

```jsx
import { useState, useEffect } from 'react';

function UserList() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    async function fetchUsers() {
      try {
        const response = await fetch('https://jsonplaceholder.typicode.com/users');
        const data = await response.json();
        setUsers(data);
      } catch (error) {
        console.error('Error:', error);
      } finally {
        setLoading(false);
      }
    }
    
    fetchUsers();
  }, []); // Run once on mount
  
  if (loading) return <p>Loading...</p>;
  
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

---

## 4. Debugging End-to-End

**Time**: 25 minutes

### 4.1 The Debugging Loop

**Reproduce → Isolate → Fix → Verify**

```
1. REPRODUCE: Make the bug happen consistently
   ↓
2. ISOLATE: Find where exactly it breaks
   ↓
3. FIX: Make minimal change to fix it
   ↓
4. VERIFY: Confirm fix works and doesn't break other things
```

### 4.2 Debugging Tools

**Browser DevTools**:
- **Console**: See errors and logs
- **Network Tab**: See API requests/responses
- **Elements**: Inspect HTML/CSS
- **Sources**: Set breakpoints in code

**React DevTools**:
- Inspect component tree
- View props and state
- Track performance

### 4.3 Common API Bugs

**Bug 1: CORS Error**
```
Error: Access to fetch at 'https://api.example.com' from origin
'http://localhost:3000' has been blocked by CORS policy
```

**Cause**: Browser blocking cross-origin request

**Fix**: Use API proxy or server-side fetch

**Bug 2: Undefined Data**
```
TypeError: Cannot read property 'map' of undefined
```

**Cause**: Trying to use data before it loads

**Fix**: Add loading state or null check
```jsx
{users && users.map(user => <li key={user.id}>{user.name}</li>)}
```

**Bug 3: Infinite Loop**
```
Warning: Maximum update depth exceeded
```

**Cause**: useEffect missing dependency array or wrong dependencies

**Fix**: Check dependency array
```jsx
useEffect(() => {
  fetchData();
}, []); // Empty = run once
```

---

## 5. Break

**Time**: 15 minutes

---

## 6. Hands-On: Fetch Data with AI

**Time**: 30 minutes

### Activity: Build Weather App

**Task**: Create app that fetches weather data from API.

**API**: OpenWeatherMap (free tier) or JSONPlaceholder

**Prompt**:
```
"Create a Next.js app that:
1. Fetches data from https://jsonplaceholder.typicode.com/users
2. Displays user cards with name, email, company
3. Shows loading state while fetching
4. Handles errors gracefully
5. Uses React hooks (useState, useEffect)
6. Styles with Tailwind CSS"
```

**Review the code**:
- Where is the fetch call?
- How is loading handled?
- What about errors?

---

## 7. Assignment Overview

### Assignment 4: API Integration

**Task**: Build a app that consumes a public API.

**Options**:
1. **Joke App** - Fetch random jokes from API
2. **Crypto Prices** - Display Bitcoin/Ethereum prices
3. **Pokemon Cards** - Show Pokemon data

**Requirements**:
- Use `fetch` or Axios
- Display loading state
- Handle errors
- Clean, responsive UI

**Deliverables**:
- Next.js app with API integration
- Screenshot of working app
- Code explanation

---

## 8. Summary

### Today We Learned

✅ **SSR vs CSR**:
- When to use each
- Trade-offs
- Next.js hybrid approach

✅ **APIs**:
- REST fundamentals
- JSON format
- Fetch API

✅ **Debugging**:
- Reproduce → Isolate → Fix → Verify
- DevTools
- Common bugs and fixes

### Next Lesson: Databases & Deployment

In **Lesson 5**, you will:
- Learn database basics (Supabase)
- Create tables and migrations
- Implement CRUD operations
- Deploy to Vercel

### Preparation

- [ ] Complete Assignment 4
- [ ] Practice debugging with DevTools
- [ ] Create free Supabase account

---

**End of Lesson 4** 🚀
