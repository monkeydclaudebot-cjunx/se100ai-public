# SE100: AI-Assisted Web Development
## Capstone Project - EventHub Event Ticketing Platform

**Course Code**: SE100  
**Academic Term**: Spring 2026  
**Project Duration**: 3 weeks (Weeks 6-8)  
**Assessment Weight**: 40% of final grade  
**Instructor**: [Instructor Name]  
**Office Hours**: By appointment

---

## Table of Contents

1. [Course Overview](#1-course-overview)
2. [Learning Outcomes](#2-learning-outcomes)
3. [Project Brief](#3-project-brief)
4. [Technical Requirements](#4-technical-requirements)
5. [Deliverables](#5-deliverables)
6. [Assessment Criteria](#6-assessment-criteria)
7. [Submission Requirements](#7-submission-requirements)
8. [Academic Integrity](#8-academic-integrity)
9. [Appendices](#9-appendices)

---

## 1. Course Overview

SE100 introduces students to modern full-stack web development through an AI-assisted pedagogical approach. This capstone project represents the culmination of the course, where students apply their knowledge of Next.js 15, Supabase, and AI-assisted development workflows to build a complete, production-ready web application.

### 1.1 Philosophy

This capstone follows a **spec-driven development** methodology, reflecting industry best practices:

1. **Plan First** - Students create comprehensive technical specifications before writing code
2. **AI-Assisted Implementation** - Students leverage AI tools (Cursor, Bolt.new) for code generation
3. **Integration Focus** - Students connect components and verify system behavior
4. **Understanding Validation** - Students demonstrate comprehension through Q&A defense

### 1.2 Capstone Goals

By completing this capstone, students will demonstrate the ability to:

- Translate business requirements into technical specifications
- Design normalized database schemas with appropriate relationships
- Implement full-stack CRUD operations with proper error handling
- Deploy production applications to modern cloud platforms
- Explain technical decisions and system architecture clearly

---

## 2. Learning Outcomes

Upon successful completion of this capstone, students will be able to:

### 2.1 Technical Skills (Primary)

- **LO1**: Design a relational database schema with proper table relationships and constraints
- **LO2**: Implement CRUD (Create, Read, Update, Delete) operations using Supabase PostgreSQL
- **LO3**: Build a full-stack web application using Next.js 15 App Router architecture
- **LO4**: Deploy a web application to production using Vercel with environment variables

### 2.2 Professional Skills (Secondary)

- **LO5**: Write clear technical specifications following industry documentation standards
- **LO6**: Utilize AI tools effectively for code generation while maintaining code quality
- **LO7**: Debug and troubleshoot integration issues between frontend and backend systems
- **LO8**: Articulate technical decisions in verbal and written formats

---

## 3. Project Brief

### 3.1 Project Title

**EventHub** - A simplified event ticketing and management platform

### 3.2 Problem Statement

Small event organizers (community meetups, workshops, small conferences) need a lightweight system to:

1. Manage event information (titles, dates, venues, capacity)
2. Track attendee registrations
3. Monitor event metrics (registration counts, capacity utilization)

Existing solutions (Eventbrite, Peatix) are often overly complex for small-scale events or require account creation and payment processing. EventHub provides a streamlined, no-authentication alternative for basic event management needs.

### 3.3 Target Users

- **Primary**: Event organizers managing small to medium-sized events (10-200 attendees)
- **Secondary**: Administrative staff viewing event metrics and registration data

### 3.4 Core Features (2 Maximum)

Students are required to implement **exactly two core features**:

#### Feature 1: Event Management

Organizers can perform full CRUD operations on events:

- **Create** new events with title, description, venue, date, and capacity
- **Read** and display all events in a list or grid view
- **Update** existing event details when information changes
- **Delete** events that are cancelled

**Complexity Level**: ⭐⭐ (Basic CRUD operations)

**Technical Requirements**:
- Form validation for required fields
- Immediate UI updates after database operations
- Edit form pre-populated with existing data
- Confirmation prompt for deletion

#### Feature 2: Registration System + Analytics

Organizers can register attendees and view event metrics:

- **Register** attendees with name and email for specific events
- **View** registration counts per event
- **Prevent** overbooking when event reaches capacity
- **Display** a dashboard with key metrics (total events, total registrations)

**Complexity Level**: ⭐⭐⭐ (CRUD + aggregation queries)

**Technical Requirements**:
- Capacity validation before registration
- Real-time registration count display
- Simple dashboard with aggregated metrics
- Attendee list per event

### 3.5 Out of Scope (Do Not Implement)

The following features are **explicitly excluded** from the minimum requirements:

- ❌ User authentication (login/logout)
- ❌ Row-level security (RLS) policies
- ❌ Payment processing (Stripe, etc.)
- ❌ Email notifications
- ❌ Ticket types (General/VIP pricing tiers)
- ❌ Waitlist functionality
- ❌ Image uploads (event banners)
- ❌ Advanced analytics (charts, graphs)

**Note**: Students may implement above features as bonus enhancements, but only after completing the two core features.

---

## 4. Technical Requirements

### 4.1 Technology Stack (Required)

Students **must** use the following technologies:

| Component | Technology | Version | Justification |
|-----------|-----------|---------|---------------|
| **Frontend Framework** | Next.js | 15+ | Latest App Router architecture, industry standard |
| **Database** | Supabase PostgreSQL | Latest | Managed PostgreSQL with real-time capabilities |
| **Deployment** | Vercel | Latest | Zero-config deployment, native Next.js support |
| **AI Tools** | Cursor or Bolt.new | Latest | AI-assisted code generation |

**Permission for Alternatives**: Students must obtain instructor approval before using alternative technologies.

### 4.2 Database Schema (Mandatory)

Students **must** implement the following database schema:

#### Table: events

```sql
CREATE TABLE events (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  title TEXT NOT NULL,
  description TEXT,
  venue TEXT NOT NULL,
  event_date DATE NOT NULL,
  capacity INTEGER NOT NULL CHECK (capacity > 0),
  created_at TIMESTAMP DEFAULT NOW()
);
```

#### Table: registrations

```sql
CREATE TABLE registrations (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  event_id UUID NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  attendee_name TEXT NOT NULL,
  attendee_email TEXT NOT NULL,
  registration_date TIMESTAMP DEFAULT NOW()
);
```

#### Prerequisites

```sql
-- Enable UUID extension (run once)
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
```

#### Entity Relationship

```
events (1) ─────────────────< (N) registrations
```

**Constraints**:
- `events.capacity` must be greater than 0
- `registrations.event_id` is a foreign key with CASCADE deletion
- All tables use UUID primary keys

### 4.3 Application Architecture

#### Required Routes

| Route | Purpose | Page Component |
|-------|---------|----------------|
| `/` | Home page - event listing | `app/page.tsx` |
| `/events` | Event listing (alternative to home) | `app/events/page.tsx` |
| `/events/new` | Create event form | `app/events/new/page.tsx` |
| `/events/[id]` | Event detail + registration form | `app/events/[id]/page.tsx` |
| `/events/[id]/edit` | Edit event form | `app/events/[id]/edit/page.tsx` |
| `/events/[id]/registrations` | Attendee list for event | `app/events/[id]/registrations/page.tsx` |
| `/dashboard` | Analytics dashboard | `app/dashboard/page.tsx` |

#### Required Components

| Component | Purpose | File Location |
|-----------|---------|---------------|
| `EventForm` | Reusable create/edit event form | `components/EventForm.tsx` |
| `EventCard` | Single event display card | `components/EventCard.tsx` |
| `RegistrationForm` | Attendee registration form | `components/RegistrationForm.tsx` |
| `DashboardStats` | Metric cards for dashboard | `components/DashboardStats.tsx` |

### 4.4 Development Guidelines

#### 4.4.1 AI-Assisted Development

Students are **encouraged** to use AI tools (Cursor, Bolt.new, ChatGPT) for:

- ✅ Generating boilerplate code
- ✅ Writing Supabase queries
- ✅ Creating component scaffolds
- ✅ Debugging error messages

**Requirements**:
- Students must understand code generated by AI tools
- Students must be able to explain AI-generated code during Q&A defense
- Students must verify AI-generated code matches project requirements

#### 4.4.2 Code Quality Standards

All code must adhere to the following standards:

- **Readable**: Meaningful variable names, proper indentation, comments for complex logic
- **Modular**: Components separated by responsibility, reusable where appropriate
- **Error-Handled**: Proper try-catch blocks, user-friendly error messages
- **Type-Safe**: (Optional but recommended) TypeScript or JSDoc for type clarity

#### 4.4.3 UI/UX Standards

The application must demonstrate:

- **Responsive Design**: Functional on desktop (1280px+) and mobile (375px+)
- **Form Validation**: Clear error messages, disabled submit buttons when invalid
- **Loading States**: Visual feedback during database operations
- **Navigation**: Clear page hierarchy, working links, back buttons where appropriate

---

## 5. Deliverables

### 5.1 Deliverable 1: Technical Specification (25%)

**Due Date**: End of Week 1 (Friday, 11:59 PM)  
**Format**: PDF document, 2-4 pages

**Purpose**: Demonstrate ability to plan before implementation, following industry documentation standards.

#### Required Sections

##### Section 1: Project Overview (1/2 page)

- **Project Goal**: What problem does EventHub solve?
- **Target Users**: Who will use this application?
- **Core Features**: Brief description of the two core features

##### Section 2: Database Schema (1 page)

- **Table Definitions**: List all tables with columns, data types, and constraints
- **Relationships**: Describe relationships between tables using ER diagram notation
- **ER Diagram**: Create an entity-relationship diagram using [drawdb.app](https://drawdb.app), [dbdiagram.io](https://dbdiagram.io), or similar tools

##### Section 3: Feature Breakdown (1-2 pages)

For each core feature, provide:

- **User Stories**: "As an organizer, I want to..." format
- **Page Routes**: List all pages required for this feature
- **Components**: List all components required for this feature
- **Database Queries**: List all Supabase queries required
- **Validation Logic**: Describe validation rules and error handling

##### Section 4: UI/UX Design (1/2 page)

- **Page Structure**: Describe the hierarchy of pages
- **Wireframes**: Hand-drawn or digital sketches of key screens:
  - Event listing page
  - Event detail page with registration form
  - Dashboard page

##### Section 5: Implementation Plan (1/2 page)

- **Week 1 Tasks**: Specific tasks for setting up database and Feature 1
- **Week 2 Tasks**: Specific tasks for Feature 2 and integration
- **Week 3 Tasks**: Testing, deployment, and finalization
- **Risk Assessment**: Identify 3 potential issues and mitigation strategies

#### Submission Format

- **File Name**: `spec-[github-username].pdf`
- **Upload Location**: Course learning management system (LMS)
- **Late Penalty**: 10% deduction per day late

#### Grading Rubric (25 points)

| Criteria | Points | Description |
|----------|--------|-------------|
| **Completeness** | 10 | All required sections present and filled |
| **Database Design** | 8 | Correct schema, proper relationships, valid ER diagram |
| **Clarity** | 4 | Writing is clear, concise, and professional |
| **Feasibility** | 3 | Implementation plan is realistic for 3-week timeline |

---

### 5.2 Deliverable 2: Implementation (50%)

**Due Date**: End of Week 3 (Friday, 11:59 PM)  
**Format**: Live deployed application + GitHub repository

**Purpose**: Demonstrate ability to build a production-ready full-stack application.

#### Feature 1: Event Management (25 points)

##### Required Functionality (20 points)

- [ ] **Create Event** (5 points)
  - Form captures: title, description, venue, event_date, capacity
  - All fields validated (required, correct data types)
  - Event created in Supabase database
  - Success message displayed after creation
  - Redirect to event listing after creation

- [ ] **List Events** (5 points)
  - All events displayed in grid or table format
  - Events ordered by date (ascending)
  - Each event shows: title, venue, date, capacity
  - "Create Event" button prominently displayed
  - Empty state message when no events exist

- [ ] **Edit Event** (5 points)
  - "Edit" button on each event card
  - Edit form pre-populated with existing data
  - Updates event in Supabase database
  - Success message displayed after update
  - Redirect to event listing after update

- [ ] **Delete Event** (5 points)
  - "Delete" button on each event card
  - Confirmation prompt before deletion
  - Event removed from Supabase database
  - Cascading deletion of related registrations
  - Success message displayed after deletion

##### Code Quality (5 points)

- [ ] Reusable `EventForm` component for create/edit
- [ ] Proper error handling for all Supabase operations
- [ ] Loading states during database operations
- [ ] Accessible form labels and error messages
- [ ] Clean, readable code with appropriate comments

#### Feature 2: Registration + Analytics (25 points)

##### Required Functionality (20 points)

- [ ] **Register Attendee** (5 points)
  - Form accessible from event detail page
  - Form captures: attendee_name, attendee_email
  - Email validation (basic format check)
  - Registration created in Supabase database
  - Success message displayed after registration

- [ ] **Capacity Validation** (5 points)
  - Registration count displayed on event detail page
  - Registration form disabled when event at capacity
  - Clear error message: "This event is fully booked"
  - Capacity check happens before submission (client-side) and during insertion (server-side)

- [ ] **Attendee List** (5 points)
  - "View Registrations" button on each event card
  - List shows all registrations for specific event
  - Each registration shows: name, email, registration date
  - Empty state message when no registrations exist
  - Back button to return to event listing

- [ ] **Dashboard** (5 points)
  - Metrics displayed:
    - Total number of events
    - Total number of registrations across all events
    - Number of upcoming events (event_date >= today)
  - Metrics calculated from Supabase database (not hardcoded)
  - Dashboard accessible via navigation menu
  - Metrics update in real-time after database changes

##### Code Quality (5 points)

- [ ] Reusable `RegistrationForm` component
- [ ] Reusable `DashboardStats` component
- [ ] Proper error handling for all Supabase operations
- [ ] Efficient queries (minimum number of database calls)
- [ ] Clean, readable code with appropriate comments

#### Submission Requirements

**GitHub Repository**:
- Repository name: `eventhub-[github-username]`
- Public visibility
- README.md with:
  - Project description
  - Live demo URL
  - Setup instructions
  - Technology stack used

**Vercel Deployment**:
- Live URL accessible
- All features functional in production
- Environment variables configured
- No console errors in production build

#### Grading Rubric (50 points)

| Feature | Functionality | Code Quality | Subtotal |
|---------|--------------|--------------|----------|
| **Event Management** | 20 | 5 | 25 |
| **Registration + Analytics** | 20 | 5 | 25 |
| **Total** | **40** | **10** | **50** |

---

### 5.3 Deliverable 3: Integration Verification (15%)

**Due Date**: End of Week 3 (Friday, 11:59 PM)  
**Format**: Completed integration checklist (PDF)

**Purpose**: Demonstrate ability to connect components and verify system behavior.

#### Integration Checklist

Students must complete and submit the following checklist:

##### Database Connection (5 points)

- [ ] Supabase client initialized in `lib/supabase.ts`
- [ ] Environment variables properly configured (`.env.local`)
- [ ] Can query events table (`SELECT`)
- [ ] Can insert events (`INSERT`)
- [ ] Can update events (`UPDATE`)
- [ ] Can delete events (`DELETE`)
- [ ] Can query registrations table
- [ ] Can insert registrations

##### Feature Integration (5 points)

- [ ] Event form submission → creates event in database → event appears in list
- [ ] Edit form submission → updates event in database → changes reflect in list
- [ ] Delete button → removes event from database → event disappears from list
- [ ] Registration form submission → creates registration → count updates on event page
- [ ] Dashboard loads → aggregates data from both tables → displays correct metrics

##### Navigation (5 points)

- [ ] Home page (`/`) displays correctly
- [ ] Event detail page (`/events/[id]`) displays correctly
- [ ] Create event page (`/events/new`) displays correctly
- [ ] Dashboard (`/dashboard`) displays correctly
- [ ] All navigation links work correctly
- [ ] Browser back/forward buttons work correctly

#### Verification Method

**Self-Verification**: Students test each checkbox and confirm functionality  
**Instructor Spot-Check**: Instructor will randomly verify 5-10 items during grading

#### Submission Format

- **File Name**: `integration-[github-username].pdf`
- **Content**: Completed checklist with screenshots for 5 critical items (instructor's choice)
- **Upload Location**: Course LMS

#### Grading Rubric (15 points)

| Category | Points | Description |
|----------|--------|-------------|
| **Database Connection** | 5 | All 8 items verified and working |
| **Feature Integration** | 5 | All 5 items verified and working |
| **Navigation** | 5 | All 6 items verified and working |

**Partial Credit**: Proportional to number of verified items

---

### 5.4 Deliverable 4: Q&A Defense (10%)

**Due Date**: Week 4 (Scheduled individually)  
**Format**: 10-15 minute verbal discussion with instructor  
**Location**: Office hours or scheduled appointment

**Purpose**: Verify student understanding of their implementation. Students must demonstrate they can explain technical decisions without relying on code.

#### Q&A Format

The instructor will ask **5-8 questions** from the following question bank:

##### Database & Schema (2 questions)

1. "Walk me through your database schema. Why did you choose two tables instead of one?"
2. "How do the `events` and `registrations` tables relate to each other?"
3. "Why did you use UUID primary keys instead of auto-incrementing integers?"
4. "What happens to registrations when an event is deleted? Why?"

##### Implementation (3 questions)

5. "Show me the code where your registration form connects to Supabase. Walk me through how it works."
6. "How does your application prevent overbooking when an event reaches capacity?"
7. "How does your dashboard calculate the total number of registrations?"
8. "Why did you choose to use [specific Next.js feature] in your implementation?"

##### AI Assistance (1 question)

9. "What prompts did you use to generate the Supabase queries? How did you verify the AI-generated code was correct?"
10. "Did you encounter any instances where AI-generated code didn't work? How did you debug it?"

##### Problem-Solving (2 questions)

11. "What was the most challenging bug you encountered? How did you fix it?"
12. "If you had to add a 'waitlist' feature, how would you modify your database schema and application logic?"

#### Grading Rubric (10 points)

| Criteria | Points | Description |
|----------|--------|-------------|
| **Understanding** | 5 | Demonstrates clear understanding of core concepts |
| **Clarity** | 3 | Explains technical decisions clearly and concisely |
| **Problem-Solving** | 2 | Shows ability to debug and troubleshoot issues |

#### Pass/Fail Standard

- **Pass (7-10 points)**: Student can explain core features without looking at code
- **Marginal (4-6 points)**: Student understands some concepts but struggles with others
- **Fail (0-3 points)**: Student cannot explain how their application works

**Note**: Students who fail the Q&A defense will receive a maximum of 50% for the entire capstone, regardless of other deliverable scores. This ensures students actually understand their work.

---

## 6. Assessment Criteria

### 6.1 Grade Breakdown

| Deliverable | Weight | Due Date |
|-------------|--------|----------|
| **Technical Specification** | 25% | End of Week 1 |
| **Implementation** | 50% | End of Week 3 |
| **Integration Verification** | 15% | End of Week 3 |
| **Q&A Defense** | 10% | Week 4 |
| **Total** | **100%** | |

### 6.2 Grade Scale

| Grade | Percentage | Description |
|-------|------------|-------------|
| **A** | 90-100 | Exceptional work, exceeds requirements |
| **B** | 80-89 | Strong work, meets all requirements |
| **C** | 70-79 | Adequate work, meets most requirements |
| **D** | 60-69 | Minimal work, meets basic requirements |
| **F** | 0-59 | Insufficient work, fails to meet requirements |

### 6.3 Late Submission Policy

- **Up to 24 hours late**: 10% deduction
- **24-48 hours late**: 20% deduction
- **48+ hours late**: 50% deduction
- **Extensions**: Granted only for documented emergencies (medical, family emergency)

### 6.4 Bonus Opportunities (Maximum 5% additional)

Students may earn bonus points by implementing **nice-to-have features**:

| Feature | Points | Requirements |
|---------|--------|--------------|
| **Event Images** | +2% | Add image URL field to events, display on event cards |
| **Loading Skeletons** | +1% | Add skeleton screens during data loading |
| **Form Validation Styling** | +1% | Professional validation UI (green checks, red borders) |
| **Responsive Design** | +1% | Fully functional on mobile, tablet, and desktop |
| **Error Boundary** | +1% | Implement React error boundary for graceful error handling |

**Note**: Bonus points only awarded if all core features are fully functional.

---

## 7. Submission Requirements

### 7.1 Final Submission Checklist

By the final deadline (End of Week 3), students must submit:

#### Documents (LMS)
- [ ] Technical Specification (PDF)
- [ ] Integration Verification Checklist (PDF)

#### Code Repository (GitHub)
- [ ] Public GitHub repository with:
  - [ ] Complete source code
  - [ ] README.md with project description and setup instructions
  - [ ] `.env.local.example` file (without actual API keys)

#### Live Application (Vercel)
- [ ] Deployed application with:
  - [ ] Working URL
  - [ ] All core features functional
  - [ ] No console errors in production

### 7.2 GitHub Repository Structure

```
eventhub-[username]/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── events/
│   │   ├── page.tsx
│   │   ├── new/
│   │   │   └── page.tsx
│   │   └── [id]/
│   │       ├── page.tsx
│   │       ├── edit/
│   │       │   └── page.tsx
│   │       └── registrations/
│   │           └── page.tsx
│   └── dashboard/
│       └── page.tsx
├── components/
│   ├── EventForm.tsx
│   ├── EventCard.tsx
│   ├── RegistrationForm.tsx
│   └── DashboardStats.tsx
├── lib/
│   └── supabase.ts
├── .env.local.example
├── .gitignore
├── next.config.js
├── package.json
├── README.md
└── tsconfig.json (if using TypeScript)
```

### 7.3 README.md Requirements

Each repository must include a comprehensive README:

```markdown
# EventHub - Event Ticketing Platform

## Project Overview
[Brief description of what EventHub does]

## Features
- Event management (create, read, update, delete)
- Attendee registration system
- Analytics dashboard

## Tech Stack
- Next.js 15
- Supabase (PostgreSQL)
- Vercel

## Live Demo
[Your Vercel URL]

## Setup Instructions

### Prerequisites
- Node.js 18+
- Supabase account

### Installation
1. Clone the repository
2. Install dependencies: `npm install`
3. Create Supabase project
4. Run schema SQL (see `supabase/schema.sql`)
5. Configure environment variables
6. Run development server: `npm run dev`

### Environment Variables
Create `.env.local` with:
```
NEXT_PUBLIC_SUPABASE_URL=your-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

## Development
- Start dev server: `npm run dev`
- Build for production: `npm run build`
- Run production build: `npm start`

## Deployment
Deployed to Vercel: [URL]
```

---

## 8. Academic Integrity

### 8.1 AI Usage Policy

This capstone explicitly **allows and encourages** the use of AI tools (Cursor, Bolt.new, ChatGPT, GitHub Copilot, etc.) for code generation.

**Permitted Uses**:
- ✅ Generating boilerplate code
- ✅ Writing database queries
- ✅ Debugging error messages
- ✅ Suggesting code improvements

**Prohibited Uses**:
- ❌ Copying entire projects from AI without understanding
- ❌ Using AI to generate Q&A defense answers
- ❌ Submitting AI-generated code without review and testing

**Key Principle**: Students must understand every line of code in their submission. The Q&A defense will verify understanding.

### 8.2 Collaboration Policy

**Allowed**:
- ✅ Discussing approaches and architectures with classmates
- ✅ Sharing debugging strategies
- ✅ Helping each other set up development environments
- ✅ Using AI tools independently

**Not Allowed**:
- ❌ Sharing code with classmates
- ❌ Copying code from other students (past or present)
- ❌ Using code from online sources without attribution
- ❌ Submitting work created by someone else (human or AI)

### 8.3 Attribution Requirements

Students must attribute any code, ideas, or assistance received:

- **AI Tools**: Mention in README which AI tools were used
- **Online Sources**: Cite blog posts, tutorials, or Stack Overflow answers
- **Classmates**: Acknowledge significant conceptual contributions (not code sharing)

### 8.4 Penalties for Academic Dishonesty

**First Offense**: Zero on the capstone (40% of final grade)  
**Second Offense**: F in the course, referral to academic conduct committee  

---

## 9. Appendices

### Appendix A: Supabase Setup Guide

#### Step 1: Create Supabase Project

1. Go to [supabase.com](https://supabase.com)
2. Click "Start your project"
3. Sign in with GitHub
4. Create new organization (if needed)
5. Click "New Project"
6. Fill in project details:
   - **Name**: `eventhub-[username]`
   - **Database Password**: [Generate and save securely]
   - **Region**: Choose closest to your location
7. Click "Create new project" (wait ~2 minutes for provisioning)

#### Step 2: Create Database Tables

1. Go to **SQL Editor** in left sidebar
2. Click "New Query"
3. Paste the following SQL:

```sql
-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Create events table
CREATE TABLE events (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  title TEXT NOT NULL,
  description TEXT,
  venue TEXT NOT NULL,
  event_date DATE NOT NULL,
  capacity INTEGER NOT NULL CHECK (capacity > 0),
  created_at TIMESTAMP DEFAULT NOW()
);

-- Create registrations table
CREATE TABLE registrations (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  event_id UUID NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  attendee_name TEXT NOT NULL,
  attendee_email TEXT NOT NULL,
  registration_date TIMESTAMP DEFAULT NOW()
);

-- Create index for faster queries
CREATE INDEX idx_registrations_event_id ON registrations(event_id);
```

4. Click **Run** (or press `Cmd+Enter` / `Ctrl+Enter`)
5. Verify tables created in **Table Editor**

#### Step 3: Get API Credentials

1. Go to **Settings** → **API**
2. Copy the following values:
   - **Project URL**: `https://xxxxx.supabase.co`
   - **anon public key**: Long string starting with `eyJhb...`

#### Step 4: Configure Environment Variables

1. Create `.env.local` file in project root:

```bash
NEXT_PUBLIC_SUPABASE_URL=https://xxxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhb...
```

2. Replace with your actual values
3. **Never commit** `.env.local` to GitHub (it's in `.gitignore`)

#### Step 5: Initialize Supabase Client

Create `lib/supabase.ts`:

```typescript
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!

export const supabase = createClient(supabaseUrl, supabaseAnonKey)
```

---

### Appendix B: Vercel Deployment Guide

#### Step 1: Prepare Project

1. Test locally: `npm run dev`
2. Build locally: `npm run build`
3. Verify no build errors

#### Step 2: Deploy to Vercel

1. Go to [vercel.com](https://vercel.com)
2. Sign in with GitHub
3. Click **"Add New..."** → **"Project"**
4. Import your `eventhub-[username]` repository
5. Configure project:
   - **Framework Preset**: Next.js
   - **Root Directory**: `./`
   - **Build Command**: `npm run build`
   - **Output Directory**: (auto-detected)

#### Step 3: Add Environment Variables

In Vercel project settings:

1. Go to **Settings** → **Environment Variables**
2. Add variables:
   ```
   NEXT_PUBLIC_SUPABASE_URL = [your Supabase URL]
   NEXT_PUBLIC_SUPABASE_ANON_KEY = [your Supabase anon key]
   ```
3. Apply to **Production**, **Preview**, and **Development**

#### Step 4: Deploy

1. Click **"Deploy"**
2. Wait for deployment (~2 minutes)
3. Visit generated URL: `https://eventhub-[username].vercel.app`
4. Test all features in production

---

### Appendix C: Sample Prompts for AI Tools

#### For Generating Event Form Component

**Prompt to Cursor/Bolt.new**:
```
Create a React component for an event form with the following fields:
- title (text input, required)
- description (textarea)
- venue (text input, required)
- event_date (date input, required)
- capacity (number input, required, min 1)

Requirements:
- Use React Hook Form for form handling
- Add validation for required fields
- Show error messages for invalid fields
- Disable submit button when form is invalid
- Call onSubmit prop with form data on submission

Tech stack: Next.js 15, TypeScript, Tailwind CSS
```

#### For Generating Supabase Queries

**Prompt to ChatGPT/Cursor**:
```
Write a Supabase query to insert a new event with the following data:
- title: "Tech Meetup"
- description: "Monthly tech networking event"
- venue: "Community Center"
- event_date: "2026-03-15"
- capacity: 50

The table name is 'events' and uses UUID primary key.
Return the inserted record using .select().single()
```

#### For Debugging

**Prompt to Cursor**:
```
I'm getting this error when trying to insert a registration:
"null value in column 'event_id' violates not-null constraint"

Here's my code:
[paste code]

What's wrong and how do I fix it?
```

---

### Appendix D: Common Issues and Solutions

#### Issue 1: Environment Variables Not Working in Production

**Symptom**: App works locally but fails on Vercel with Supabase errors

**Solution**:
1. Verify environment variables are set in Vercel dashboard
2. Redeploy after adding environment variables
3. Check variable names match exactly (case-sensitive)
4. Use `console.log(process.env.NEXT_PUBLIC_SUPABASE_URL)` to debug

#### Issue 2: CORS Errors

**Symptom**: Browser console shows CORS errors when calling Supabase

**Solution**:
1. Verify Supabase URL is correct (no typos)
2. Check anon key is valid (not truncated)
3. Ensure you're using `@supabase/supabase-js` package
4. Clear browser cache and try again

#### Issue 3: Database Connection Fails

**Symptom**: "Failed to fetch" or network errors

**Solution**:
1. Check Supabase project is not paused
2. Verify database is in "Active" status in Supabase dashboard
3. Check internet connection
4. Try accessing Supabase URL directly in browser

---

### Appendix E: Office Hours and Support

#### Unofficial Consultation Slots

Students may attend optional consultation sessions during Weeks 1-3:

**Schedule**:
- **Week 1-2**: Tuesday/Thursday, 3-5 PM (Room 301)
- **Week 3**: Daily office hours for final questions

**What to Expect**:
- Guidance on technical approach (not code solutions)
- Debugging assistance (students must lead debugging)
- Clarification on requirements
- Review of progress and suggestions

**What NOT to Expect**:
- Writing code for students
- Fixing bugs without student involvement
- Extending deadlines

---

## Document Control

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2026-01-20 | Initial release | SE100 Course Team |

**Document Status**: Final - Approved for Spring 2026 Term

---

**End of Document**
