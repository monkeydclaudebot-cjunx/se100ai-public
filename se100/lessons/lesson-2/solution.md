# Assignment 2: Worked Solution

**App**: Tip Calculator
**AI Tool**: Cursor

---

## Part A: Engineering Spec

```markdown
# Tip Calculator - Technical Specification

## 1. Overview
- **Project Goal**: Help users calculate tips and total bill amounts
- **Target Users**: Diners at restaurants

## 2. Features
1. Input bill amount
2. Select tip percentage (10%, 15%, 20%, Custom)
3. Calculate tip amount
4. Display total (bill + tip)
5. Split bill among X people (optional)

## 3. Technical Requirements
- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Styling**: Clean, mobile-responsive, centered layout
- **Validation**: Prevent negative numbers, empty inputs

## 4. User Stories
- As a diner, I want to enter my bill amount so I can calculate the tip
- As a diner, I want to select common tip percentages (10/15/20%) for quick calculation
- As a diner, I want to see the total amount so I know how much to pay
- As a diner splitting a bill, I want to divide the total among people

## 5. Page Structure
- **Header**: Title and brief description
- **Input Section**: Bill amount field, tip percentage buttons
- **Results Section**: Tip amount, total bill, per-person amount
- **Footer**: Simple attribution

## 6. User Flow
1. User opens page → Sees input fields and tip buttons
2. User enters bill amount (e.g., $50)
3. User clicks tip button (e.g., 15%)
4. App calculates: Tip = $7.50, Total = $57.50
5. User can optionally enter number of people to split
6. If 2 people: Per person = $28.75
```

---

## Part B: Implementation

### index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tip Calculator</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <div class="container">
    <h1>💰 Tip Calculator</h1>
    <p class="subtitle">Calculate tips quickly and easily</p>

    <div class="calculator">
      <div class="input-section">
        <label for="bill-amount">Bill Amount ($)</label>
        <input type="number" id="bill-amount" placeholder="0.00" min="0" step="0.01">
      </div>

      <div class="tip-section">
        <p>Select Tip Percentage:</p>
        <div class="tip-buttons">
          <button class="tip-btn" data-tip="10">10%</button>
          <button class="tip-btn" data-tip="15">15%</button>
          <button class="tip-btn" data-tip="20">20%</button>
        </div>
        <div class="custom-tip">
          <input type="number" id="custom-tip" placeholder="Custom %" min="0" max="100">
        </div>
      </div>

      <div class="split-section">
        <label for="split-count">Split Between:</label>
        <input type="number" id="split-count" value="1" min="1">
        <span>people</span>
      </div>

      <button id="calculate-btn" class="calculate-btn">Calculate</button>

      <div class="results" id="results">
        <div class="result-item">
          <span>Tip Amount:</span>
          <span id="tip-amount">$0.00</span>
        </div>
        <div class="result-item total">
          <span>Total:</span>
          <span id="total-amount">$0.00</span>
        </div>
        <div class="result-item">
          <span>Per Person:</span>
          <span id="per-person">$0.00</span>
        </div>
      </div>
    </div>
  </div>
  <script src="script.js"></script>
</body>
</html>
```

### styles.css

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.container {
  background: white;
  border-radius: 20px;
  padding: 40px;
  max-width: 500px;
  width: 100%;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
}

h1 {
  text-align: center;
  color: #667eea;
  margin-bottom: 10px;
}

.subtitle {
  text-align: center;
  color: #666;
  margin-bottom: 30px;
}

.calculator > * {
  margin-bottom: 20px;
}

.input-section label, .split-section label {
  display: block;
  margin-bottom: 8px;
  color: #333;
  font-weight: 600;
}

input[type="number"] {
  width: 100%;
  padding: 12px;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 16px;
  transition: border-color 0.3s;
}

input[type="number"]:focus {
  outline: none;
  border-color: #667eea;
}

.tip-buttons {
  display: flex;
  gap: 10px;
  margin-bottom: 10px;
}

.tip-btn {
  flex: 1;
  padding: 12px;
  background: #f5f5f5;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
}

.tip-btn:hover, .tip-btn.active {
  background: #667eea;
  color: white;
  border-color: #667eea;
}

.split-section {
  display: flex;
  align-items: center;
  gap: 10px;
}

.split-section input {
  width: 80px;
}

.calculate-btn {
  width: 100%;
  padding: 16px;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 18px;
  font-weight: 700;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.calculate-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 20px rgba(102, 126, 234, 0.4);
}

.results {
  background: #f9f9f9;
  padding: 20px;
  border-radius: 12px;
  display: none;
}

.results.show {
  display: block;
}

.result-item {
  display: flex;
  justify-content: space-between;
  padding: 10px 0;
  border-bottom: 1px solid #e0e0e0;
}

.result-item:last-child {
  border-bottom: none;
}

.result-item.total {
  font-size: 20px;
  font-weight: 700;
  color: #667eea;
}

@media (max-width: 480px) {
  .container {
    padding: 24px;
  }
  
  h1 {
    font-size: 24px;
  }
  
  .tip-buttons {
    flex-direction: column;
  }
}
```

### script.js

```javascript
// Select DOM elements
const billAmountInput = document.getElementById('bill-amount');
const tipButtons = document.querySelectorAll('.tip-btn');
const customTipInput = document.getElementById('custom-tip');
const splitCountInput = document.getElementById('split-count');
const calculateBtn = document.getElementById('calculate-btn');
const resultsDiv = document.getElementById('results');
const tipAmountDisplay = document.getElementById('tip-amount');
const totalAmountDisplay = document.getElementById('total-amount');
const perPersonDisplay = document.getElementById('per-person');

// Variable to store selected tip percentage
let selectedTip = 0;

// Add click event listeners to tip buttons
tipButtons.forEach(button => {
  button.addEventListener('click', () => {
    // Remove active class from all buttons
    tipButtons.forEach(btn => btn.classList.remove('active'));
    
    // Add active class to clicked button
    button.classList.add('active');
    
    // Get tip percentage from data attribute
    selectedTip = parseFloat(button.dataset.tip);
    
    // Clear custom tip input
    customTipInput.value = '';
  });
});

// Custom tip input listener
customTipInput.addEventListener('input', () => {
  // Remove active class from buttons
  tipButtons.forEach(btn => btn.classList.remove('active'));
  
  // Use custom value
  selectedTip = parseFloat(customTipInput.value) || 0;
});

// Calculate button click handler
calculateBtn.addEventListener('click', () => {
  // Get bill amount
  const billAmount = parseFloat(billAmountInput.value);
  
  // Validate input
  if (isNaN(billAmount) || billAmount <= 0) {
    alert('Please enter a valid bill amount');
    return;
  }
  
  // Calculate tip amount
  const tipAmount = billAmount * (selectedTip / 100);
  
  // Calculate total
  const totalAmount = billAmount + tipAmount;
  
  // Get number of people to split
  const splitCount = parseInt(splitCountInput.value) || 1;
  
  // Calculate per person
  const perPerson = totalAmount / splitCount;
  
  // Display results
  tipAmountDisplay.textContent = '$' + tipAmount.toFixed(2);
  totalAmountDisplay.textContent = '$' + totalAmount.toFixed(2);
  perPersonDisplay.textContent = '$' + perPerson.toFixed(2);
  
  // Show results section
  resultsDiv.classList.add('show');
});

// Auto-calculate on enter key in inputs
billAmountInput.addEventListener('keypress', (e) => {
  if (e.key === 'Enter') calculateBtn.click();
});
```

---

## Code Explanation

### JavaScript Concepts Used

1. **Variables**:
   - `const` for DOM elements (won't change)
   - `let` for `selectedTip` (can change when buttons clicked)

2. **DOM Selection**:
   - `document.getElementById()` - Get single element
   - `document.querySelectorAll()` - Get multiple elements

3. **Event Listeners**:
   - `click` - Button clicks
   - `input` - Input field changes
   - `keypress` - Enter key detection

4. **Functions**:
   - Arrow functions in event listeners
   - Inline calculations

5. **Conditional Logic**:
   - `if (isNaN(billAmount))` - Input validation

6. **DOM Manipulation**:
   - `classList.add()` / `classList.remove()` - Toggle CSS classes
   - `textContent` - Update text content
   - `parseFloat()` / `parseInt()` - Convert strings to numbers

### Step-by-Step Flow

1. **Page Loads**:
   - Variables declared, DOM elements selected
   - Event listeners attached to buttons and inputs

2. **User Clicks Tip Button**:
   - Remove 'active' class from all buttons
   - Add 'active' class to clicked button
   - Store tip percentage in `selectedTip` variable
   - Clear custom tip input

3. **User Enters Bill & Clicks Calculate**:
   - Get bill amount from input
   - Validate: Check if number and greater than 0
   - If invalid: Show alert
   - If valid:
     - Calculate: `tipAmount = bill * (tip / 100)`
     - Calculate: `total = bill + tip`
     - Get split count (people to divide between)
     - Calculate: `perPerson = total / splitCount`
     - Update display elements
     - Show results section

---

**This solution demonstrates clean, semantic HTML, responsive CSS with Flexbox, and modular JavaScript with clear separation of concerns.**
