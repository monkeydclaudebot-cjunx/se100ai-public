# Lesson 2: AI IDE Mastery & JavaScript Fundamentals

**SE100: AI-Assisted Web Development**
**Duration**: 3 hours + 15 minute break

---

## Learning Outcomes

By the end of this lesson, you will be able to:

1. **Initialize a Git repository and commit changes** with version control discipline
2. **Navigate an AI IDE** and explain the difference between autocomplete, chat, and agent modes
3. **Write a technical engineering specification** using an LLM
4. **Build a simple JavaScript program** with LLM assistance and explain the code

---

## Prerequisites Checklist

Before starting Lesson 2, ensure you have:

- [ ] **GitHub account** - Create at [github.com](https://github.com)
- [ ] **Git installed** - Download from [git-scm.com](https://git-scm.com)
- [ ] **AI IDE installed** - Choose one:
  - [Cursor](https://cursor.com) (free student tier available)
  - [Zed](https://zed.dev) (free, open-source)
- [ ] **Node.js installed** - Download from [nodejs.org](https://nodejs.org) (LTS version)

---

## Table of Contents

1. [Git: Version Control Fundamentals](#1-git-version-control-fundamentals)
2. [AI IDE: Your Development Environment](#2-ai-ide-your-development-environment)
3. [JavaScript: Reading Code for Comprehension](#3-javascript-reading-code-for-comprehension)
4. [Practice: Logic Injection with JavaScript](#4-practice-logic-injection-with-javascript)
5. [Break](#5-break)
6. [Engineering Specs: Planning Before Coding](#6-engineering-specs-planning-before-coding)
7. [Hands-On: Building a JS Program with AI](#7-hands-on-building-a-js-program-with-ai)
8. [Assignment Overview](#8-assignment-overview)
9. [Summary](#9-summary)

---

## 1. Git: Version Control Fundamentals

**Time**: 30 minutes

### 1.1 What is Git?

**Git** is a version control system that tracks changes to your code over time. It's like a time machine for your projects.

**Why Git Matters**:
- Undo mistakes: "Broke something? Go back to yesterday's version."
- Collaborate: Multiple people can work on the same code
- Experiment: Try new features safely (branching)

### 1.2 Core Git Concepts

**Repository (Repo)**: A folder that Git tracks
```
my-project/     ← Git repository
  ├── index.html
  ├── styles.css
  └── script.js
```

**Commit**: A snapshot of your code at a point in time
```
Commit 1: "Initial commit - added HTML structure"
Commit 2: "Added CSS styling"
Commit 3: "Fixed button color bug"
```

**Log**: History of all commits

### 1.3 Single-Developer Git Workflow

**Basic Commands**:

```bash
# Start tracking a folder
git init

# Check what changed
git status

# Stage files (prepare for commit)
git add filename.html
git add .  # Add all files

# Commit (save snapshot)
git commit -m "Describe your changes"

# View history
git log
```

### 1.4 Activity: Git Workflow Practice

**Step 1**: Create a new folder
```bash
mkdir git-practice
cd git-practice
```

**Step 2**: Initialize Git
```bash
git init
```
Output: `Initialized empty Git repository`

**Step 3**: Create a file
```bash
echo "<h1>Hello Git</h1>" > index.html
```

**Step 4**: Check status
```bash
git status
```
Output: `Untracked files: index.html`

**Step 5**: Stage and commit
```bash
git add index.html
git commit -m "Initial commit - added HTML"
```

**Step 6**: View history
```bash
git log
```
Output: Shows your commit with message, author, timestamp

### 1.5 Commit Discipline

**Good Commit Messages**:
- ✅ "Add navigation bar with links"
- ✅ "Fix button alignment on mobile"
- ✅ "Implement dark mode toggle"

**Bad Commit Messages**:
- ❌ "Update stuff"
- ❌ "Fix"
- ❌ "Changes"

**Rule**: Commit messages should answer: **"What did you change and why?"**

---

## 2. AI IDE: Your Development Environment

**Time**: 30 minutes

### 2.1 What is an AI IDE?

An **AI-powered Integrated Development Environment** is a code editor with built-in AI assistance. It's like having a senior developer pair-programming with you.

**Traditional IDE vs AI IDE**:

| Feature | Traditional IDE | AI IDE |
|---------|----------------|--------|
| Code completion | Basic autocomplete | Context-aware suggestions |
| Debugging | Manual error search | AI explains errors |
| Documentation | Look up online | AI explains inline |
| Code generation | Type manually | AI generates from prompt |

### 2.2 Popular AI IDEs

**Option 1: Cursor** (Recommended for this course)
- **URL**: [cursor.com](https://cursor.com)
- **Based on**: VS Code (familiar interface)
- **AI**: Claude 3.5 + GPT-4
- **Student tier**: Free Pro for 1 year
- **Best for**: Full-stack development, chat + code generation

**Option 2: Zed**
- **URL**: [zed.dev](https://zed.dev)
- **Built from scratch**: Fast, lightweight
- **AI**: Claude + GPT-4
- **Cost**: Free, open-source
- **Best for**: Performance, simplicity

**Option 3: GitHub Copilot + VS Code**
- **URL**: [github.com/features/copilot](https://github.com/features/copilot)
- **AI**: OpenAI Codex
- **Cost**: $10/month (free for students)
- **Best for**: Autocomplete-focused workflow

### 2.3 AI IDE Modes: When to Use What

Most AI IDEs have 3 modes of interaction:

#### Mode 1: Autocomplete (Inline Suggestions)

**What it does**: Suggests code as you type, like a smarter autocomplete

**When to use**:
- Writing boilerplate code
- Completing function names
- Generating repetitive patterns

**Example**:
```
Type: function add(
AI suggests: a, b) { return a + b; }
```

**Pros**: Fast, non-intrusive
**Cons**: Limited to current line/context

#### Mode 2: Chat (Conversational AI)

**What it does**: Chat interface where you ask questions and get code

**When to use**:
- Explaining code ("How does this function work?")
- Generating small snippets ("Create a for loop")
- Debugging ("Why is this variable undefined?")

**Example Prompt**:
```
"Create a JavaScript function that takes an array of numbers
and returns the sum"
```

**AI Response**:
```javascript
function sumArray(numbers) {
  return numbers.reduce((sum, num) => sum + num, 0);
}
```

**Pros**: Flexible, good for learning
**Cons**: Can lose context of entire codebase

#### Mode 3: Agent (Autonomous Multi-Step Actions)

**What it does**: AI performs multiple actions across files (edit, create, refactor)

**When to use**:
- Large refactors ("Rename this variable across all files")
- Creating features ("Add a dark mode toggle to the entire app")
- Fixing bugs ("Find and fix the login bug")

**Example Prompt**:
```
"Refactor the styling in styles.css to use CSS variables
for colors, then update all components to use those variables"
```

**AI Actions**:
1. Reads styles.css
2. Creates CSS variables
3. Searches all files for color references
4. Replaces hardcoded colors with variables
5. Creates a summary of changes

**Pros**: Powerful, handles complex tasks
**Cons**: Can make unexpected changes, review carefully

### 2.4 Activity: Explore Your AI IDE

**Task**: Open your chosen AI IDE (Cursor, Zed, or Copilot+VS Code)

**Exercise 1: Autocomplete**
1. Create a new file: `practice.js`
2. Type: `function greet(`
3. Wait for autocomplete suggestion
4. Accept or modify the suggestion

**Exercise 2: Chat**
1. Open the AI chat panel (Cmd+L in Cursor, Cmd+Shift+J in Zed)
2. Ask: "Create a JavaScript function that checks if a number is even"
3. Review the generated code
4. Ask: "Explain line by line how this function works"

**Exercise 3: Agent** (if available)
1. Create a file: `test.html`
2. Add: `<h1>Test</h1><p>Paragraph</p>`
3. Prompt (Agent mode): "Convert this HTML to use semantic tags and add CSS styling"
4. Review the changes made

---

## 3. JavaScript: Reading Code for Comprehension

**Time**: 40 minutes

### 3.1 What is JavaScript?

**JavaScript** is a programming language that makes websites interactive. While HTML provides structure and CSS provides style, **JavaScript provides behavior**.

**Examples of JavaScript**:
- Clicking a button and something happening
- Form validation before submission
- Loading new content without page reload
- Animations and transitions

### 3.2 JavaScript Data Types

**Primitive Types** (basic building blocks):

| Type | Example | Description |
|------|---------|-------------|
| `string` | `"Hello"`, `'World'` | Text |
| `number` | `42`, `3.14`, `-5` | Numbers (integers, decimals) |
| `boolean` | `true`, `false` | True or false |
| `undefined` | `undefined` | Value not assigned |
| `null` | `null` | Intentional empty value |

**Example**:
```javascript
let name = "Alice";        // string
let age = 30;              // number
let isStudent = true;      // boolean
let job;                   // undefined (no value assigned)
let empty = null;          // null (intentionally empty)
```

### 3.3 Variables: Storing Data

**Variables** are containers for storing data values.

**Declaring Variables**:
```javascript
let userName = "John";     // Can change later
const PI = 3.14159;        // Cannot change (constant)
var old = "legacy";        // Old way (avoid)
```

**Best Practice**: Use `const` by default, `let` if you need to reassign.

**Example**:
```javascript
const maxUsers = 100;      // This won't change
let currentUsers = 50;     // This might change
currentUsers = 51;         // ✅ Allowed
maxUsers = 101;            // ❌ Error: can't reassign const
```

### 3.4 Functions: Reusable Code Blocks

**Functions** are reusable blocks of code that perform a specific task.

**Function Declaration**:
```javascript
function greet(name) {
  return "Hello, " + name;
}
```

**Calling a Function**:
```javascript
let message = greet("Alice");
console.log(message);  // Output: "Hello, Alice"
```

**Anatomy of a Function**:
```
function greet(name) {
  return "Hello, " + name;
}
    ↓      ↓     ↓
   keyword name  parameter
                (input)
}
              ↓
         return statement
         (output)
```

### 3.5 Arrow Functions (Modern Syntax)

**Arrow functions** are a shorter way to write functions (ES6+).

**Traditional**:
```javascript
function add(a, b) {
  return a + b;
}
```

**Arrow**:
```javascript
const add = (a, b) => {
  return a + b;
};
```

**Shorthand** (single expression):
```javascript
const add = (a, b) => a + b;
```

### 3.6 Control Flow: Making Decisions

**Conditional (if/else)**:
```javascript
let age = 18;

if (age >= 18) {
  console.log("You can vote");
} else {
  console.log("You cannot vote yet");
}
```

**Comparison Operators**:
| Operator | Meaning | Example |
|----------|---------|---------|
| `===` | Equal (strict) | `5 === 5` → `true` |
| `!==` | Not equal | `5 !== 3` → `true` |
| `>` | Greater than | `10 > 5` → `true` |
| `<` | Less than | `3 < 7` → `true` |
| `>=` | Greater or equal | `5 >= 5` → `true` |

### 3.7 Loops: Repeating Actions

**For Loop** (repeat specific number of times):
```javascript
for (let i = 0; i < 5; i++) {
  console.log("Count: " + i);
}
// Output:
// Count: 0
// Count: 1
// Count: 2
// Count: 3
// Count: 4
```

**For...of Loop** (iterate over arrays):
```javascript
const fruits = ["apple", "banana", "cherry"];

for (const fruit of fruits) {
  console.log(fruit);
}
// Output:
// apple
// banana
// cherry
```

### 3.8 Arrays: Lists of Data

**Arrays** store multiple values in a single variable.

```javascript
const shoppingList = ["milk", "eggs", "bread"];
//         index:     0       1        2
```

**Accessing Elements**:
```javascript
console.log(shoppingList[0]);  // "milk" (first item)
console.log(shoppingList[2]);  // "bread" (third item)
```

**Array Methods**:
```javascript
const numbers = [1, 2, 3, 4, 5];

numbers.length        // 5 (array length)
numbers.push(6)       // Add 6 to end → [1,2,3,4,5,6]
numbers.pop()         // Remove last item → [1,2,3,4,5]
numbers.map(n => n*2) // Double each → [2,4,6,8,10]
```

### 3.9 Glass Box Exercise: Reading JavaScript

**Exercise**: Predict the output before reading the explanation.

```javascript
const prices = [10, 20, 30];
let total = 0;

for (const price of prices) {
  total = total + price;
}

console.log(total);
```

**Prediction**: What will `total` be?

<details>
<summary>Click to reveal answer</summary>

**Answer**: `60`

**Explanation**:
1. `prices` array: `[10, 20, 30]`
2. `total` starts at `0`
3. Loop iteration 1: `total = 0 + 10` → `total = 10`
4. Loop iteration 2: `total = 10 + 20` → `total = 30`
5. Loop iteration 3: `total = 30 + 30` → `total = 60`
6. Output: `60`

</details>

---

## 4. Practice: Logic Injection with JavaScript

**Time**: 30 minutes

### 4.1 What is Logic Injection?

**Logic injection** means adding interactive behavior to an existing webpage using JavaScript.

**Example**: Your Lesson 1 landing page is static (HTML/CSS only). With JavaScript, you can:
- Toggle dark mode
- Count button clicks
- Validate form inputs
- Show/hide content

### 4.2 Activity: Add Dark Mode Toggle

**Task**: Add a dark mode toggle to your Lesson 1 landing page.

**Step 1**: Open your Lesson 1 project in your AI IDE

**Step 2**: Create a new file: `script.js`

**Step 3**: Write (or AI-generate) the following code:

```javascript
// Select the dark mode button
const darkModeButton = document.getElementById('dark-mode-toggle');

// Select the body element
const body = document.body;

// Add click event listener
darkModeButton.addEventListener('click', () => {
  // Toggle 'dark-mode' class on body
  body.classList.toggle('dark-mode');

  // Check if dark mode is active
  const isDarkMode = body.classList.contains('dark-mode');

  // Update button text
  if (isDarkMode) {
    darkModeButton.textContent = '☀️ Light Mode';
  } else {
    darkModeButton.textContent = '🌙 Dark Mode';
  }
});
```

**Step 4**: Add CSS for dark mode in `styles.css`:

```css
/* Dark mode styles */
body.dark-mode {
  background-color: #1a1a1a;
  color: #f0f0f0;
}

body.dark-mode h1,
body.dark-mode h2,
body.dark-mode h3 {
  color: #ffffff;
}

body.dark-mode .feature-card {
  background-color: #2a2a2a;
  border-color: #444;
}
```

**Step 5**: Add button to HTML (in `<body>`):

```html
<button id="dark-mode-toggle">🌙 Dark Mode</button>
```

**Step 6**: Link script in HTML (before `</body>`):

```html
<script src="script.js"></script>
```

**Step 7**: Test in browser
1. Open `index.html` in browser
2. Click the dark mode button
3. Verify colors change
4. Click again to toggle back

### 4.3 Activity: Click Counter

**Task**: Create a button that counts how many times it's been clicked.

**Code**:

```javascript
// Get button and display elements
const counterButton = document.getElementById('counter-button');
const countDisplay = document.getElementById('count-display');

// Initialize count
let count = 0;

// Add click event listener
counterButton.addEventListener('click', () => {
  // Increment count
  count = count + 1;

  // Update display
  countDisplay.textContent = 'Count: ' + count;
});
```

**HTML to add**:

```html
<button id="counter-button">Click Me!</button>
<p id="count-display">Count: 0</p>
```

**Test**: Click the button multiple times. Does the count increase?

---

## 5. Break

**Time**: 15 minutes

**During the break**:
- Stretch, hydrate
- Discuss with a neighbor: "Which AI IDE mode (autocomplete/chat/agent) do you think you'll use most?"
- Check your Git repository: Are your commits organized?

---

## 6. Engineering Specs: Planning Before Coding

**Time**: 25 minutes

### 6.1 What is an Engineering Spec?

An **engineering specification** (or "spec") is a document that describes what you're building before you build it. It's like an architect's blueprint before construction.

**Why Write Specs?**
- Clarify requirements (avoid building the wrong thing)
- Communicate with team members
- Provide context for AI to generate better code
- Plan architecture before implementation

### 6.2 Spec-Driven Workflow

**Traditional Workflow**:
```
Idea → Code → Debug → Fix → Hope it's right
```

**Spec-Driven Workflow**:
```
Idea → Spec → Refine Spec → Code → (Works because we planned)
```

### 6.3 The "Prompt → Refine → New Thread" Pattern

When working with AI to create specs:

**Step 1: Initial Prompt**
```
"Create a technical specification for a simple to-do list app
with the following features:
- Add new tasks
- Mark tasks as complete
- Delete tasks
- Local storage to persist data"
```

**Step 2: Refine in Same Thread**
```
"Add to the spec:
- Use HTML5, CSS3, vanilla JavaScript
- Mobile-responsive design
- Include data validation (prevent empty tasks)"
```

**Step 3: Start New Thread** (for implementation)
```
"I have a spec for a to-do app. Here it is: [paste spec]
Please generate the HTML structure based on section 3.1."
```

**Why New Thread?**
- AI can lose context in long conversations
- Starting fresh with the spec ensures focused output
- Different threads for different phases (spec → frontend → backend)

### 6.4 Spec Template

Use this template for your engineering specs:

```markdown
# [Project Name] - Technical Specification

## 1. Overview
- **Project Goal**: [What problem does it solve?]
- **Target Users**: [Who will use this?]

## 2. Features
- **Feature 1**: [Description]
- **Feature 2**: [Description]
- **Feature 3**: [Description]

## 3. Technical Requirements
- **Frontend**: [HTML/CSS/JS, React, etc.]
- **Backend**: [Node.js, Python, etc.]
- **Database**: [PostgreSQL, MongoDB, etc.]

## 4. User Stories
- As a [user], I want to [action] so that [benefit]
- Example: "As a user, I want to add tasks so that I can remember them"

## 5. Page Structure
- Page 1: [Description]
- Page 2: [Description]

## 6. Database Schema (if applicable)
- Table 1: [Columns and types]
- Table 2: [Columns and types]

## 7. API Endpoints (if applicable)
- GET /api/tasks - Retrieve all tasks
- POST /api/tasks - Create new task
```

---

## 7. Hands-On: Building a JS Program with AI

**Time**: 30 minutes

### 7.1 Activity: Create a Temperature Converter

**Task**: Build a web app that converts Celsius to Fahrenheit (and vice versa).

**Step 1: Write the Spec**

Use the template above. Write a spec for:
- **Feature 1**: Input field for temperature
- **Feature 2**: Dropdown to select unit (Celsius/Fahrenheit)
- **Feature 3**: Button to convert
- **Feature 4**: Display result

**Step 2: Generate with AI**

**Prompt**:
```
"Generate HTML, CSS, and JavaScript for a temperature converter
based on this spec:

[paste your spec]

Requirements:
- Single HTML file with embedded CSS and JavaScript
- Clean, modern design
- Input validation (prevent empty input)
- Clear error messages
- Use semantic HTML"
```

**Step 3: Review the Code**

Read through the generated code. Can you explain:
- How the input field works?
- What happens when the button is clicked?
- How the conversion formula is applied?

**Step 4: Test and Refine**

1. Open in browser
2. Test with: 0°C, 100°C, -40°C
3. Verify correct results
4. If issues, ask AI: "The conversion is wrong. Here's what I'm seeing..."

**Expected Formulas**:
- Celsius to Fahrenheit: `(°C × 9/5) + 32 = °F`
- Fahrenheit to Celsius: `(°F - 32) × 5/9 = °C`

---

## 8. Assignment Overview

**Time**: 10 minutes

### Assignment 2A: Engineering Specification (15-30 minutes)

**Task**: Write a technical spec for a web app.

**Choose one**:
1. **Password Strength Checker** - User enters password, app shows strength (weak/medium/strong)
2. **Tip Calculator** - User enters bill amount and tip %, app calculates total
3. **Unit Converter** - Convert between units (km/miles, kg/lbs, etc.)

**Requirements**:
1. Use the spec template from Section 6.4
2. Include all 7 sections (or mark N/A if not applicable)
3. Write 3-5 user stories
4. List all pages/views needed

**Deliverable**: Word/PDF document (2-3 pages)

### Assignment 2B: JavaScript Program with AI (15-30 minutes)

**Task**: Implement the spec from Assignment 2A using AI assistance.

**Requirements**:
1. Use your AI IDE (Cursor, Zed, etc.)
2. Prompt AI to generate code based on your spec
3. Save all generated files (HTML, CSS, JS)
4. Create a document explaining:
   - What does each file do?
   - What JavaScript concepts are used (variables, functions, loops, etc.)?
   - How does the program work step by step?

**Deliverables**:
1. Zip file with code files
2. Explanation document (2-3 pages)
3. Screenshot of AI chat history showing prompts

---

## 9. Summary

### Today We Learned

✅ **Git Fundamentals**:
- `git init`, `git add`, `git commit`, `git log`
- Commit discipline: Write clear, descriptive messages
- Version control for single-developer workflows

✅ **AI IDE Mastery**:
- Three modes: Autocomplete, Chat, Agent
- When to use each mode
- Cursor, Zed, Copilot comparison

✅ **JavaScript Fundamentals**:
- Data types: string, number, boolean, null, undefined
- Variables: `const` and `let`
- Functions: Traditional and arrow syntax
- Control flow: if/else, for loops
- Arrays: Lists of data

✅ **Logic Injection**:
- Adding interactivity to static pages
- Dark mode toggle example
- Click counter example

✅ **Engineering Specs**:
- Spec-driven development workflow
- Prompt → Refine → New Thread pattern
- Spec template for planning

### Next Lesson: Modern Frameworks & Full-Stack Architecture

In **Lesson 3**, you will:
- Learn React and Next.js basics
- Port HTML/CSS/JS to React components
- Understand component-based architecture
- Read and explain React hooks (useState, useEffect)

### Preparation for Lesson 3

- [ ] Complete Assignment 2A and 2B
- [ ] Practice Git: Create a repo, make 3 commits
- [ ] Explore your AI IDE's chat mode
- [ ] Review JavaScript fundamentals from today

---

**End of Lesson 2**

**Remember**: Use AI as a tool, not a crutch. Understand every line of code you generate.

See you in Lesson 3! 🚀
