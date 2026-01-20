# Assignment 4: Worked Solution

**App**: Joke Fetcher using Official Joke API

---

## Part 1: Complete Code

### app/page.tsx

```tsx
'use client';

import { useState, useEffect } from 'react';
import styles from './page.module.css';

interface Joke {
  setup: string;
  punchline: string;
}

export default function JokeApp() {
  const [joke, setJoke] = useState<Joke | null>(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  async function fetchJoke() {
    setLoading(true);
    setError(null);
    
    try {
      const response = await fetch('https://official-joke-api.appspot.com/random_joke');
      
      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }
      
      const data: Joke = await response.json();
      setJoke(data);
      
    } catch (err) {
      setError('Failed to fetch joke. Please try again.');
      console.error('Error:', err);
      
    } finally {
      setLoading(false);
    }
  }

  // Load joke on mount
  useEffect(() => {
    fetchJoke();
  }, []);

  return (
    <div className={styles.container}>
      <h1 className={styles.title}>😂 Random Joke Generator</h1>
      
      {loading && <p className={styles.loading}>Loading joke...</p>}
      
      {error && <p className={styles.error}>{error}</p>}
      
      {joke && !loading && (
        <div className={styles.jokeCard}>
          <p className={styles.setup}>{joke.setup}</p>
          <p className={styles.punchline}>{joke.punchline}</p>
        </div>
      )}
      
      <button
        onClick={fetchJoke}
        disabled={loading}
        className={`${styles.button} ${loading ? styles.disabled : ''}`}
      >
        {loading ? 'Loading...' : 'Get New Joke'}
      </button>
    </div>
  );
}
```

### app/page.module.css

```css
.container {
  max-width: 600px;
  margin: 0 auto;
  padding: 40px 20px;
  text-align: center;
}

.title {
  font-size: 36px;
  margin-bottom: 40px;
  color: #333;
}

.jokeCard {
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 16px;
  padding: 40px;
  margin-bottom: 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.setup {
  font-size: 20px;
  color: #333;
  margin-bottom: 20px;
  line-height: 1.6;
}

.punchline {
  font-size: 22px;
  color: #2ecc71;
  font-weight: 700;
  line-height: 1.6;
}

.loading {
  font-size: 18px;
  color: #666;
  font-style: italic;
}

.error {
  color: #e74c3c;
  font-weight: 600;
  padding: 16px;
  background: #fadbd8;
  border-radius: 8px;
  margin-bottom: 20px;
}

.button {
  background: #9b59b6;
  color: white;
  border: none;
  padding: 16px 32px;
  font-size: 18px;
  font-weight: 600;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s;
}

.button:hover:not(.disabled) {
  background: #8e44ad;
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(155, 89, 182, 0.4);
}

.button.disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

@media (max-width: 480px) {
  .title {
    font-size: 28px;
  }
  
  .setup {
    font-size: 18px;
  }
  
  .punchline {
    font-size: 20px;
  }
}
```

---

## Part 2: Code Explanation

### How Data Flows

```
Component Mounts
        ↓
useEffect runs (empty deps = once)
        ↓
fetchJoke() called
        ↓
setLoading(true) → Shows "Loading..."
        ↓
fetch() request to API
        ↓
Wait for response...
        ↓
Response arrives
        ↓
Parse JSON → {setup, punchline}
        ↓
setJoke(data) → Stores joke in state
        ↓
setLoading(false) → Hides "Loading..."
        ↓
React re-renders with joke data
        ↓
User sees setup + punchline
        ↓
User clicks "Get New Joke"
        ↓
fetchJoke() runs again
        ↓
New joke fetched and displayed
```

### Key Concepts

**1. useState - Managing Multiple States**:
```tsx
const [joke, setJoke] = useState<Joke | null>(null);  // API data
const [loading, setLoading] = useState(false);          // Loading status
const [error, setError] = useState<string | null>(null);  // Error message
```

**2. useEffect - Run on Mount**:
```tsx
useEffect(() => {
  fetchJoke();  // Fetch joke when component mounts
}, []);  // Empty array = run once
```

**3. Async/Await**:
```tsx
async function fetchJoke() {
  setLoading(true);
  try {
    const response = await fetch(...);  // Wait for API
    const data = await response.json();  // Wait for parsing
    setJoke(data);
  } catch (err) {
    setError('Failed...');
  } finally {
    setLoading(false);  // Always runs (success or error)
  }
}
```

**4. Conditional Rendering**:
```tsx
{loading && <p>Loading...</p>}          // Show only if loading
{error && <p>{error}</p>}              // Show only if error
{joke && !loading && (                 // Show joke if exists & not loading
  <div>
    <p>{joke.setup}</p>
    <p>{joke.punchline}</p>
  </div>
)}
```

**5. TypeScript Interface**:
```tsx
interface Joke {
  setup: string;
  punchline: string;
}
```
Ensures type safety - `joke.setup` will definitely be a string.

---

## Part 3: Error Handling Strategy

### Try-Catch-Finally Pattern

```tsx
try {
  // 1. Make request
  const response = await fetch(url);
  
  // 2. Check for HTTP errors
  if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`);
  }
  
  // 3. Parse data
  const data = await response.json();
  setJoke(data);
  
} catch (err) {
  // 4. Handle any errors
  setError('Failed to fetch joke. Please try again.');
  console.error('Error:', err);
  
} finally {
  // 5. Cleanup (always runs)
  setLoading(false);
}
```

### Errors Handled

1. **Network errors**: No internet, server down
2. **HTTP errors**: 404, 500, etc.
3. **JSON parse errors**: Invalid JSON response
4. **Timeout errors**: Slow server response

All caught by `catch` block and displayed to user.

---

## Part 4: Loading State Management

### Why Three States?

Modern apps need three states for async operations:

| State | Meaning | UI |
|-------|---------|-----|
| `loading: true` | Fetching data | Show spinner/"Loading..." |
| `error: string` | Something broke | Show error message |
| `joke: data` | Success! | Show content |

**Order matters**:
```tsx
{loading && <p>Loading...</p>}       // Check first
{error && <p>{error}</p>}           // Check second
{joke && !loading && (              // Check last (only if not loading)
  <div>{/* joke content */}</div>
)}
```

---

**This solution demonstrates:**
- ✅ API integration with fetch
- ✅ TypeScript for type safety
- ✅ Multiple useState hooks
- ✅ useEffect for lifecycle
- ✅ Error handling (try/catch)
- ✅ Loading states
- ✅ Conditional rendering
- ✅ Responsive design
- ✅ Accessibility (button states)
