# Assignment 3: Worked Solution

**Component**: ProductCard for E-commerce

---

## Part 1: Component Code

### ProductCard.tsx

```tsx
'use client';

import { useState } from 'react';
import styles from './ProductCard.module.css';

interface ProductCardProps {
  name: string;
  price: number;
  image: string;
  description: string;
  inStock: boolean;
}

export default function ProductCard({
  name,
  price,
  image,
  description,
  inStock,
}: ProductCardProps) {
  const [cartCount, setCartCount] = useState(0);
  
  function handleAddToCart() {
    if (inStock) {
      setCartCount(cartCount + 1);
    }
  }
  
  return (
    <div className={styles.card}>
      <img src={image} alt={name} className={styles.image} />
      <h3 className={styles.name}>{name}</h3>
      <p className={styles.price}>${price.toFixed(2)}</p>
      <p className={styles.description}>{description}</p>
      
      <button
        onClick={handleAddToCart}
        disabled={!inStock}
        className={`${styles.button} ${!inStock ? styles.disabled : ''}`}
      >
        {inStock ? 'Add to Cart' : 'Out of Stock'}
      </button>
      
      {cartCount > 0 && (
        <p className={styles.cartCount}>In cart: {cartCount}</p>
      )}
    </div>
  );
}
```

### ProductCard.module.css

```css
.card {
  border: 1px solid #e0e0e0;
  border-radius: 12px;
  padding: 20px;
  max-width: 300px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s, box-shadow 0.2s;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
}

.image {
  width: 100%;
  height: 200px;
  object-fit: cover;
  border-radius: 8px;
  margin-bottom: 16px;
}

.name {
  font-size: 20px;
  font-weight: 600;
  margin: 0 0 8px 0;
  color: #333;
}

.price {
  font-size: 24px;
  font-weight: 700;
  color: #2ecc71;
  margin: 0 0 12px 0;
}

.description {
  font-size: 14px;
  color: #666;
  line-height: 1.5;
  margin: 0 0 16px 0;
}

.button {
  width: 100%;
  padding: 12px;
  background: #3498db;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.button:hover:not(.disabled) {
  background: #2980b9;
}

.button.disabled {
  background: #95a5a6;
  cursor: not-allowed;
}

.cartCount {
  margin-top: 12px;
  font-weight: 600;
  color: #3498db;
}

@media (max-width: 480px) {
  .card {
    max-width: 100%;
  }
}
```

### app/page.tsx (Usage Example)

```tsx
import ProductCard from '@/components/ProductCard';

export default function Home() {
  return (
    <div style={{ padding: '40px', display: 'flex', gap: '20px', flexWrap: 'wrap' }}>
      <ProductCard
        name="Wireless Headphones"
        price={79.99}
        image="/headphones.jpg"
        description="Premium noise-cancelling wireless headphones with 20-hour battery life."
        inStock={true}
      />
      
      <ProductCard
        name="Smart Watch"
        price={199.99}
        image="/watch.jpg"
        description="Fitness tracker with heart rate monitor, GPS, and water resistance."
        inStock={true}
      />
      
      <ProductCard
        name="USB-C Hub"
        price={49.99}
        image="/hub.jpg"
        description="7-in-1 USB-C hub with HDMI, USB 3.0, and SD card reader."
        inStock={false}
      />
    </div>
  );
}
```

---

## Part 2: Code Explanation

### Component Breakdown

**Import Section**:
```tsx
'use client';  // Marks this as a Client Component (can use hooks)
import { useState } from 'react';  // Hook for managing state
import styles from './ProductCard.module.css';  // CSS modules
```

**Interface** (TypeScript):
```tsx
interface ProductCardProps {
  name: string;      // Product name
  price: number;     // Price in dollars
  image: string;     // Image URL
  description: string;  // Product description
  inStock: boolean;  // Availability status
}
```

**State Declaration**:
```tsx
const [cartCount, setCartCount] = useState(0);
```
- `cartCount`: Current cart count (starts at 0)
- `setCartCount`: Function to update count
- `useState(0)`: Initial value is 0

**Handler Function**:
```tsx
function handleAddToCart() {
  if (inStock) {
    setCartCount(cartCount + 1);  // Increment count
  }
}
```

**Conditional Rendering**:
```tsx
{cartCount > 0 && (
  <p className={styles.cartCount}>In cart: {cartCount}</p>
)}
```
- Shows cart count ONLY if greater than 0
- Pattern: `{condition && <element>}`

**Dynamic Classes**:
```tsx
className={`${styles.button} ${!inStock ? styles.disabled : ''}`}
```
- Base class: `styles.button`
- Additional class if out of stock: `styles.disabled`

---

## Part 3: How It Works

### Data Flow

```
Parent Component (page.tsx)
        ↓
Pass props (name, price, etc.)
        ↓
ProductCard receives props
        ↓
Render: Display props in UI
        ↓
User clicks "Add to Cart"
        ↓
handleAddToCart() runs
        ↓
setCartCount(cartCount + 1)
        ↓
React re-renders component
        ↓
New cart count displayed
```

### State Management

**Initial State**: `cartCount = 0`

**After first click**:
1. `handleAddToCart()` called
2. `setCartCount(0 + 1)` → State becomes 1
3. React detects state change
4. Component re-renders
5. Display shows "In cart: 1"

**After second click**:
1. State was 1
2. `setCartCount(1 + 1)` → State becomes 2
3. Re-render with new count

### Key Concepts

1. **Props**: Data passed FROM parent TO child (read-only in child)
2. **State**: Data managed WITHIN component (can change with setState)
3. **Reactivity**: React auto-renders when state changes
4. **Conditional Rendering**: Show/hide elements based on conditions

---

**This solution demonstrates:**
- ✅ TypeScript interfaces for type safety
- ✅ React hooks (useState)
- ✅ CSS modules for scoped styling
- ✅ Responsive design
- ✅ Conditional rendering
- ✅ Event handling
- ✅ Props-based reusability
