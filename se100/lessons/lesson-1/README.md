# Lesson 1: AI-Assisted Web Foundations & Rapid Prototyping

**SE100: AI-Assisted Web Development**
**Duration**: 3 hours + 15 minute break
**Target Audience**: Mid-career switchers, beginner-friendly

---

## Learning Outcomes

By the end of this lesson, you will be able to:

1. **Explain the client-server model and the HTTP request-response cycle**
2. **Read and predict the output of HTML & CSS code without execution** (Glass Box verification)
3. **Write effective prompts for UI generation using the RTCO framework** (Role-Task-Context-Output)
4. **Deploy a live, multi-section landing page using a web app generator** (Bolt.new/Lovable)

---

## Table of Contents

1. [Introduction to Internet & Modern Web Architecture](#1-introduction-to-internet--modern-web-architecture)
2. [Understanding Modern Web Applications](#2-understanding-modern-web-applications)
3. [Prompt Engineering with RTCO Framework](#3-prompt-engineering-with-rtco-framework)
4. [Reading HTML: The Structure of the Web](#4-reading-html-the-structure-of-the-web)
5. [Reading CSS: Styling the Web](#5-reading-css-styling-the-web)
6. [Hands-On: Generating a Landing Page with AI](#6-hands-on-generating-a-landing-page-with-ai)
7. [Break](#7-break)
8. [Glass Box Verification: Reading Your Generated Code](#8-glass-box-verification-reading-your-generated-code)
9. [Assignment Overview](#9-assignment-overview)
10. [Summary & Next Steps](#10-summary--next-steps)

---

## 1. Introduction to Internet & Modern Web Architecture

**Time**: 20 minutes

### 1.1 What is the Internet?

The internet is a global network of computers connected to each other. When you visit a website, your computer (the **client**) sends a request to another computer (the **server**) that stores the website files.

**Key Concept: The Client-Server Model**

```
┌─────────────┐                    ┌─────────────┐
│   CLIENT    │                    │   SERVER    │
│ (Your Laptop)│  Request/Response  │  (Website)  │
└─────────────┘◄────────────────────►└─────────────┘
```

- **Client**: The device that requests information (your phone, laptop)
- **Server**: A computer that stores and serves websites
- **Request**: What your browser sends (e.g., "Show me google.com")
- **Response**: What the server sends back (HTML, CSS, JavaScript files)

### 1.2 The HTTP Request-Response Cycle

When you type a URL in your browser:

```
1. You type: https://www.example.com
              ↓
2. Browser looks up the server address (DNS)
              ↓
3. Browser sends HTTP GET request
              ↓
4. Server processes request
              ↓
5. Server sends back HTML, CSS, JS files
              ↓
6. Browser renders the webpage
```

**Real-World Analogy**: Think of it like ordering food at a restaurant:
- You (client) look at the menu and decide what you want
- You tell the waiter (HTTP request) your order
- The kitchen (server) prepares your food
- The waiter brings your food (HTTP response) back to you

### 1.3 Static vs. Dynamic Websites

**Static Websites**:
- Same content for every visitor
- No database
- Example: A company's "About Us" page

**Dynamic Web Applications**:
- Content changes based on user
- Connects to databases
- Example: Facebook, Instagram, Gmail

**In this course**, we'll build **dynamic web applications** using modern tools.

---

## 2. Understanding Modern Web Applications

**Time**: 15 minutes

### 2.1 What Makes a Web Application "Modern"?

Traditional websites (1990s-2000s):
- HTML for structure
- CSS for basic styling
- JavaScript for simple interactivity

Modern web applications (2020s):
- **Frontend**: React, Next.js, Vue (interactive UI)
- **Backend**: Node.js, Python, server-side logic
- **Database**: PostgreSQL, MongoDB (store data)
- **APIs**: Connect frontend to backend

### 2.2 The Full-Stack Architecture

```
┌──────────────────────────────────────────────────────┐
│                  USER INTERFACE                       │
│           (What users see & click)                    │
│        HTML + CSS + JavaScript (React)                │
└──────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────┐
│                    FRONTEND                           │
│         (Runs in user's browser)                      │
│              Next.js / React                          │
└──────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────┐
│                    BACKEND                            │
│         (Runs on server)                              │
│           Next.js Server / API                        │
└──────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────┐
│                   DATABASE                            │
│         (Stores user data, content)                   │
│              Supabase / PostgreSQL                    │
└──────────────────────────────────────────────────────┘
```

### 2.3 Why AI-Assisted Development?

**Traditional Approach**:
- Learn HTML syntax (2 weeks)
- Learn CSS syntax (2 weeks)
- Learn JavaScript basics (4 weeks)
- Build your first app (8 weeks)
- **Total**: 4 months before building anything real

**AI-Assisted Approach** (This Course):
- Generate a working app in **Lesson 1** (today!)
- Spend 6 lessons understanding how it works
- **Total**: Build immediately, understand deeply

**The "Predict-Verify-Refine" Method**:
1. **Predict**: What will this code do?
2. **Verify**: Run it and check if you were right
3. **Refine**: Fix bugs or improve the code

---

## 3. Prompt Engineering with RTCO Framework

**Time**: 25 minutes

### 3.1 What is Prompt Engineering?

Prompt engineering is the art of giving clear, structured instructions to AI tools to get the results you want.

**Bad Prompt**:
```
"Make a website"
```
→ Result: Generic, doesn't match your vision

**Good Prompt**:
```
"Create a landing page for a coffee shop called 'Morning Brew'
located in Singapore. Include: hero section with coffee cup image,
3 featured drinks (latte, cappuccino, espresso), about us section,
and contact information. Use warm colors (brown, orange, cream)."
```
→ Result: Specific, matches requirements

### 3.2 The RTCO Framework

**RTCO** stands for **Role-Task-Context-Output**. Use this structure for every AI prompt.

| Component | Purpose | Example |
|-----------|---------|---------|
| **Role** | Who should the AI act as? | "Act as a senior web designer" |
| **Task** | What should the AI do? | "Create a landing page for..." |
| **Context** | Background information | "This is for a local Singapore café targeting students" |
| **Output** | What should the result be? | "Generate HTML/CSS code with responsive design" |

**Example RTCO Prompt**:

```
ROLE: Act as a professional web designer with 10 years of experience
creating modern, minimalist websites.

TASK: Create a single-page landing page for a fitness gym called
"FitZone Singapore".

CONTEXT:
- Target audience: Working professionals aged 25-40
- Location: Downtown Singapore (CBD area)
- Brand personality: Energetic, motivating, modern
- Key selling points: 24/7 access, personal trainers, modern equipment

OUTPUT:
- HTML structure with semantic tags
- Modern CSS with flexbox/grid
- Sections: Hero, Services, Pricing, Testimonials, Contact
- Mobile-responsive design
- Color scheme: Black, yellow, white
```

### 3.3 Practice: Writing Your First RTCO Prompt

**Exercise** (5 minutes):

Write a prompt for a landing page. Choose one:
- A pet adoption agency
- A language learning app
- A vegan restaurant

**Template**:
```
ROLE: [Who is the AI?]

TASK: [What should it create?]

CONTEXT:
- Target audience: [Who is this for?]
- Location: [Where? Singapore or other]
- Brand personality: [What's the vibe?]

OUTPUT:
- Sections needed: [List 3-5 sections]
- Style: [Modern, playful, professional, etc.]
- Colors: [Color preferences]
```

**Share your prompt** with a neighbor. Discuss how you can improve it.

---

## 4. Reading HTML: The Structure of the Web

**Time**: 30 minutes

### 4.1 What is HTML?

**HTML** (HyperText Markup Language) is the skeleton of every webpage. It defines the **structure** and **content**.

**Key Principle**: HTML is about **meaning**, not appearance. (Appearance is CSS's job)

### 4.2 HTML Tags: The Building Blocks

HTML uses "tags" to mark up content. Tags usually come in pairs: an **opening tag** and a **closing tag**.

```html
<h1>This is a heading</h1>
<p>This is a paragraph.</p>
<button>Click me</button>
```

| Tag | Meaning | Example Use |
|-----|---------|-------------|
| `<h1>` to `<h6>` | Headings (1 = biggest) | Page title, section titles |
| `<p>` | Paragraph | Blocks of text |
| `<button>` | Clickable button | "Sign Up", "Submit" |
| `<div>` | Generic container | Groups content together |
| `<span>` | Inline container | Styles part of text |
| `<a>` | Link (anchor) | Navigation, external links |
| `<img>` | Image | Photos, graphics |
| `<ul>`, `<ol>` | Lists (bullet, numbered) | Features, steps |

### 4.3 HTML Structure: The "Tree"

HTML documents have a hierarchical structure like a family tree:

```html
<body>                           ← Root (body of page)
  <header>                       ← Child of body
    <h1>FitZone Gym</h1>         ← Child of header
    <nav>                        ← Sibling of h1
      <a href="/">Home</a>       ← Child of nav
      <a href="/about">About</a>
    </nav>
  </header>
  <main>                         ← Sibling of header
    <section>
      <h2>Our Services</h2>
      <p>Personal training...</p>
    </section>
  </main>
</body>
```

### 4.4 Glass Box Exercise: Reading HTML

**Exercise**: Predict what this HTML will look like **before** you see it rendered.

```html
<div>
  <h1>Welcome to Coffee Haven</h1>
  <p>Your daily dose of caffeine.</p>
  <button>Order Now</button>
</div>
```

**Prediction** (write down):
- What will be the largest text?
- How many buttons will there be?
- What will the button say?

**Now verify**: Imagine this rendered. Were you correct?

### 4.5 Common HTML Patterns

**Pattern 1: Navigation Bar**
```html
<nav>
  <a href="/">Home</a>
  <a href="/about">About</a>
  <a href="/contact">Contact</a>
</nav>
```

**Pattern 2: Hero Section** (top of landing page)
```html
<section class="hero">
  <h1>Headline Goes Here</h1>
  <p>Subheadline or tagline.</p>
  <button>Call to Action</button>
</section>
```

**Pattern 3: Card Layout** (features, products)
```html
<div class="card">
  <h3>Feature Title</h3>
  <p>Feature description goes here.</p>
</div>
```

### 4.6 Self-Check

Without looking at notes, answer:
1. What does HTML stand for?
2. Is HTML about structure or appearance?
3. Name 3 HTML tags and their uses.

---

## 5. Reading CSS: Styling the Web

**Time**: 30 minutes

### 5.1 What is CSS?

**CSS** (Cascading Style Sheets) controls the **appearance** of HTML elements. It makes websites look good.

**HTML** = Structure (skeleton)
**CSS** = Style (skin, clothes, makeup)

### 5.2 CSS Syntax

CSS uses **selectors** and **declarations**:

```css
selector {
  property: value;
  property: value;
}
```

**Example**:
```css
h1 {
  color: blue;
  font-size: 32px;
  text-align: center;
}
```

This means: "Make all `<h1>` elements blue, 32 pixels large, and centered."

### 5.3 Common CSS Properties

| Property | What it Does | Example Values |
|----------|--------------|----------------|
| `color` | Text color | `red`, `#ff0000`, `rgb(255,0,0)` |
| `background-color` | Background color | `white`, `#ffffff` |
| `font-size` | Text size | `16px`, `1.5rem`, `150%` |
| `margin` | Space outside element | `10px`, `20px 10px` |
| `padding` | Space inside element | `15px` |
| `display` | Layout behavior | `flex`, `grid`, `block` |
| `flex-direction` | Flex container direction | `row`, `column` |

### 5.4 The Box Model

Every HTML element is a box:

```
┌──────────────────────────────────────┐
│          MARGIN (outside)             │
│  ┌─────────────────────────────────┐ │
│  │       BORDER                     │ │
│  │  ┌───────────────────────────┐  │ │
│  │  │      PADDING              │  │
│  │  │  ┌─────────────────────┐  │  │
│  │  │  │   CONTENT           │  │
│  │  │  │   (text, images)    │  │
│  │  │  └─────────────────────┘  │  │
│  │  │                           │  │
│  │  └───────────────────────────┘  │ │
│  │                                 │ │
│  └─────────────────────────────────┘ │
└──────────────────────────────────────┘
```

- **Content**: The actual stuff (text, image)
- **Padding**: Space between content and border
- **Border**: A line around the element
- **Margin**: Space between this element and others

### 5.5 Flexbox: Modern Layout

Flexbox is a CSS layout system that makes arranging items easy.

**Basic Flexbox**:
```css
.container {
  display: flex;          /* Enable flexbox */
  flex-direction: row;    /* Items go left-to-right */
  justify-content: space-between;  /* Space out items */
  align-items: center;    /* Center vertically */
}
```

**Example**:
```html
<div class="container">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>
```

With the CSS above, these items will be:
- Arranged horizontally (left to right)
- Spread out with space between them
- Centered vertically

### 5.6 Glass Box Exercise: Reading CSS

**Exercise**: Predict what this CSS does to this HTML.

**HTML**:
```html
<div class="box">
  <h1>Hello</h1>
</div>
```

**CSS**:
```css
.box {
  background-color: lightblue;
  padding: 20px;
  margin: 10px;
  text-align: center;
}

.box h1 {
  color: white;
  font-size: 24px;
}
```

**Prediction**:
1. What color will the box background be?
2. How much space will be inside the box?
3. What color will the "Hello" text be?

**Verify**: Imagine or sketch the result. Check your answers.

### 5.7 Responsive Design with Media Queries

Websites should look good on phones, tablets, and desktops. CSS uses "media queries" for this:

```css
/* Default: Mobile-first styles */
.container {
  display: flex;
  flex-direction: column;  /* Stack items vertically */
}

/* Tablets and larger */
@media (min-width: 768px) {
  .container {
    flex-direction: row;  /* Items go horizontally */
  }
}
```

**How it works**:
- On mobile (small screens): Items stack vertically
- On tablets/desktop (768px+): Items arrange horizontally

---

## 6. Hands-On: Generating a Landing Page with AI

**Time**: 40 minutes

### 6.1 Choosing Your AI Prototyping Tool

For this course, we recommend one of these tools:

**Option 1: Bolt.new** (Recommended)
- Go to [bolt.new](https://bolt.new)
- Free tier available
- Generates full-stack apps

**Option 2: Lovable**
- Go to [lovable.dev](https://lovable.dev)
- Good for React apps
- Easy UI for edits

**Option 3: v0.dev** (by Vercel)
- Go to [v0.dev](https://v0.dev)
- Great for React components
- Clean, modern output

### 6.2 Activity: Generate Your Landing Page

**Step 1**: Open your chosen AI prototyper (Bolt.new recommended)

**Step 2**: Write a prompt using RTCO framework

**Example Prompt Template** (customize this):

```
ROLE: Act as a professional web designer specializing in
modern, minimalist landing pages.

TASK: Create a single-page landing website for
[YOUR BUSINESS/IDEA].

CONTEXT:
- Business name: [Name]
- Target audience: [Who is this for?]
- Location: [Singapore or other]
- Brand personality: [Choose: Modern, Playful, Professional, Luxury, Friendly]
- Key selling points: [List 3 main features/services]

OUTPUT REQUIREMENTS:
- Sections: Hero, Features/Services, About, Contact
- Style: [Modern, colorful, minimalist, etc.]
- Color scheme: [2-3 colors]
- Layout: Mobile-responsive
- Include: At least one button in Hero section
```

**Step 3**: Paste your prompt and hit generate

**Step 4**: Wait for AI to generate (usually 10-30 seconds)

**Step 5**: Explore the generated code
- Look at the file structure (usually panel on the left)
- Open the main HTML or page file
- Read through the code - can you identify the HTML tags you learned?

### 6.3 Reflection Questions

Answer these in your notebook or discuss with a partner:

1. **Did the AI generate what you expected?** If not, what was different?
2. **What HTML tags do you recognize?** List 3-5 tags you can identify.
3. **What CSS properties do you see?** List 2-3 properties and their values.
4. **Is the layout mobile-responsive?** How can you tell?

---

## 7. Break

**Time**: 15 minutes

**Optional Discussion**: Share your generated landing page with a classmate. Compare:
- What business did you each choose?
- What sections did the AI include?
- What colors did the AI use?

---

## 8. Glass Box Verification: Reading Your Generated Code

**Time**: 25 minutes

### 8.1 The "Glass Box" Philosophy

In traditional programming courses, students write code from scratch. In this course, AI generates code, but **you must understand it**.

**Glass Box** (not Black Box):
- ✅ You can see inside the code
- ✅ You can explain what each part does
- ✅ You can modify it when needed

**Black Box** (what we DON'T want):
- ❌ Code just "magically works"
- ❌ You don't know how it works
- ❌ You can't fix bugs or make changes

### 8.2 Activity: Code Reading Challenge

Open your AI-generated landing page code. Find and identify:

**Part 1: HTML Structure** (10 minutes)

1. Find the **heading** tag. What level is it (`<h1>`, `<h2>`, etc.)?
2. Find the **hero section**. What makes it the hero? (Hint: Look for the main content at the top)
3. Find at least **3 links** (`<a>` tags). Where do they link to?
4. Find at least **2 buttons** (`<button>` tags). What text do they display?

**Part 2: CSS Styling** (10 minutes)

1. Find the **background color** property. What color is used?
2. Find **font-size** property. How large is the main heading?
3. Find a **flexbox** or **grid** layout. How are items arranged?
4. Find **media query** (if present). What changes on mobile vs desktop?

**Part 3: Explain to a Partner** (5 minutes)

Turn to a neighbor and explain:
- "The hero section works by..."
- "The navigation bar is styled with..."
- "The buttons are arranged using..."

### 8.3 Predict-Verify-Refine in Action

**Step 1: Predict**
Look at this code snippet from your generated page. What will it look like?

```css
.hero {
  background: linear-gradient(to right, #ff6b6b, #ffd93d);
  color: white;
  padding: 80px 20px;
  text-align: center;
}
```

Write down your prediction:
- What colors will you see?
- Where will text be aligned?
- How much space around the content?

**Step 2: Verify**
Look at the actual rendered page in the preview. Were you correct?

**Step 3: Refine** (Optional)
If you want to change something, what would you modify?
- Change colors? Modify `#ff6b6b` and `#ffd93d`
- Change spacing? Modify `80px 20px`
- Change text position? Modify `text-align: center`

---

## 9. Assignment Overview

**Time**: 10 minutes

### 9.1 Assignment 1: Replicate a Landing Page

**Due**: Next lesson (Lesson 2)
**Duration**: 45-60 minutes

**Task**:
Choose a modern website (e.g., Airbnb, Stripe, Shopify homepage) and replicate its landing page structure using an AI prototyping tool (Bolt.new, Lovable, or v0.dev).

**Requirements**:
1. **Screenshot** of the original website
2. **Generated code** (download or copy files)
3. **Chat history screenshots** showing your prompts
4. **Explanation document** (Word/Google Doc) describing:
   - What does each file do?
   - What HTML structure did you use?
   - What CSS styling did you apply?

**Deliverables**:
1. Zipped folder with:
   - Screenshots (original website)
   - Generated code files
   - Chat history screenshots
2. Explanation document (Word/PDF)

### 9.2 Grading Criteria

| Criteria | Points |
|----------|--------|
| **Similarity to Original** | 30 |
| Code Quality & Structure | 25 |
| Prompt Quality (RTCO used?) | 20 |
| Explanation Clarity | 25 |
| **Total** | **100** |

### 9.3 Tips for Success

1. **Choose a simple landing page first** - Don't pick something overly complex
2. **Use RTCO for your prompts** - Better prompts = better results
3. **Iterate and refine** - First attempt won't be perfect, that's okay!
4. **Document your process** - Take screenshots of each prompt

---

## 10. Summary & Next Steps

**Time**: 5 minutes

### 10.1 Today We Learned

✅ **Internet & Web Architecture**:
- Client-server model
- HTTP request-response cycle
- Static vs. dynamic websites

✅ **HTML** (Structure):
- Tags, elements, hierarchy
- Semantic HTML
- Common patterns (nav, hero, cards)

✅ **CSS** (Styling):
- Properties and values
- Box model
- Flexbox layout
- Responsive design with media queries

✅ **Prompt Engineering**:
- RTCO framework (Role-Task-Context-Output)
- Writing effective prompts
- Iterating and refining

✅ **AI-Assisted Development**:
- Generated a landing page using Bolt.new/Lovable/v0
- Read and understood the generated code
- Glass Box verification method

### 10.2 Next Lesson: AI IDE Mastery & JavaScript Fundamentals

In **Lesson 2**, you will:

1. **Set up Git** - Version control for your code
2. **Install an AI IDE** - Cursor, Zed, or other AI-powered editor
3. **Learn JavaScript basics** - Data types, functions, loops
4. **Add interactivity** - Dark mode toggle, click counter
5. **Write your first JS program** with AI assistance

### 10.3 Preparation for Next Lesson

**Before Lesson 2**, make sure you have:

- [ ] **GitHub account** - Create at [github.com](https://github.com) (free)
- [ ] **Git installed** - Download from [git-scm.com](https://git-scm.com)
- [ ] **AI IDE chosen** - Decide between Cursor, Zed, or another AI IDE
  - **Cursor**: [cursor.com](https://cursor.com) (free student tier available)
  - **Zed**: [zed.dev](https://zed.dev) (free, open-source)
- [ ] **Node.js installed** - Download from [nodejs.org](https://nodejs.org) (LTS version)

**Optional Reading**:
- "What is Git?" by GitHub Guides
- "JavaScript Basics" on MDN Web Docs

### 10.4 Questions?

If you have questions before next lesson:
- Join the course Discord/Slack
- Email instructor at [instructor email]
- Attend office hours: [time/location]

---

## Additional Resources

### Practice Resources

1. **HTML Practice**: [HTML Dog Beginner Tutorial](https://www.htmldog.com/guides/html/beginner/)
2. **CSS Practice**: [CSS Tricks Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
3. **Prompt Engineering**: [OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)

### Tools Used Today

1. **Bolt.new**: [bolt.new](https://bolt.new)
2. **Lovable**: [lovable.dev](https://lovable.dev)
3. **v0.dev**: [v0.dev](https://v0.dev)

### Coding Help

1. **MDN Web Docs**: [developer.mozilla.org](https://developer.mozilla.org) - Best reference for HTML/CSS/JS
2. **W3Schools**: [w3schools.com](https://www.w3schools.com) - Beginner-friendly tutorials
3. **Can I Use**: [caniuse.com](https://caniuse.com) - Check browser compatibility

---

**End of Lesson 1**

**Remember**: In this course, we don't just write code - we **understand** code. Use the Glass Box method: read, predict, verify, refine.

See you in Lesson 2! 🚀
