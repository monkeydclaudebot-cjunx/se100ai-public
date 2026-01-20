# Lesson 5: Database Integration & Production Deployment (Part 1)

**SE100: AI-Assisted Web Development**
**Duration**: 3 hours + 15 minute break

---

## Learning Outcomes

1. Provision cloud databases and create tables with AI-assisted SQL
2. Understand environment variables and security
3. Implement basic CRUD operations

---

## Table of Contents

1. [Databases: Why They Exist](#1-databases-why-they-exist)
2. [Supabase: Quick Start](#2-supabase-quick-start)
3. [Database Design: Tables & Relationships](#3-database-design-tables--relationships)
4. [CRUD Operations](#4-crud-operations)
5. [Break](#5-break)
6. [Hands-On: Build EventHub Part 1](#6-hands-on-build-eventhub-part-1)
7. [Capstone Guidance](#7-capstone-guidance)
8. [Summary](#8-summary)

---

## 1. Databases: Why They Exist

**Time**: 20 minutes

### 1.1 What is a Database?

A **database** is an organized collection of data, stored and accessed electronically.

**Analogy**: Database = Super-powered Excel
- Excel: Good for small data, single user
- Database: Handles massive data, multiple users, relationships

### 1.2 Relational Databases

**Relational databases** store data in tables that can relate to each other.

**Example**: E-commerce database

```
users table:
┌─────┬────────────┬─────────────────┐
│ id  │ name       │ email           │
├─────┼────────────┼─────────────────┤
│ 1   │ Alice      │ alice@ex.com    │
│ 2   │ Bob        │ bob@ex.com      │
└─────┴────────────┴─────────────────┘

orders table:
┌─────┬──────────┬─────────┐
│ id  │ user_id  │ total   │
├─────┼──────────┼─────────┤
│ 101 │ 1        │ $50.00  │
│ 102 │ 1        │ $75.00  │
│ 103 │ 2        │ $30.00  │
└─────┴──────────┴─────────┘
       ↓
   foreign key
   (references users.id)
```

**Relationship**: One user can have many orders (1:N)

---

## 2. Supabase: Quick Start

**Time**: 30 minutes

### 2.1 What is Supabase?

**Supabase** = Firebase alternative + PostgreSQL database

**Features**:
- PostgreSQL database
- Authentication (optional)
- Real-time subscriptions
- Storage (files/images)
- AI assistant for SQL

### 2.2 Create Supabase Project

**Step 1**: Go to [supabase.com](https://supabase.com)
**Step 2**: Sign in with GitHub
**Step 3**: Click "New Project"
**Step 4**: Fill in details:
- Name: `eventhub-yourname`
- Database Password: [Generate and save securely]
- Region: Closest to you
**Step 5**: Wait for provisioning (~2 minutes)

### 2.3 Get API Credentials

**Navigate**: Settings → API

**Copy these values**:
```
Project URL: https://xxxxx.supabase.co
Anon Public Key: eyJhb...
```

### 2.4 Environment Variables

**Never hardcode API keys!** Use environment variables.

**Create** `.env.local`:
```bash
NEXT_PUBLIC_SUPABASE_URL=https://xxxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhb...
```

**Use in code**:
```javascript
const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL;
const supabaseKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY;
```

---

## 3. Database Design: Tables & Relationships

**Time**: 35 minutes

### 3.1 EventHub Database Schema

**For the capstone**, we'll build EventHub:

**Table: events**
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

**Table: registrations**
```sql
CREATE TABLE registrations (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  event_id UUID NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  attendee_name TEXT NOT NULL,
  attendee_email TEXT NOT NULL,
  registration_date TIMESTAMP DEFAULT NOW()
);
```

### 3.2 Understanding the Schema

**Events table**:
- `id`: Unique identifier (UUID)
- `title`: Event name
- `venue`: Location
- `event_date`: When it happens
- `capacity`: Max attendees

**Registrations table**:
- `event_id`: Links to events table (foreign key)
- `attendee_name`: Who registered
- `attendee_email`: Contact email

**Relationship**: One event has many registrations (1:N)

### 3.3 Create Tables with AI

**Prompt AI**:
```
"Generate SQL for Supabase to create these tables:

1. 'events' table with columns:
   - id (UUID, primary key)
   - title (text, required)
   - description (text, optional)
   - venue (text, required)
   - event_date (date, required)
   - capacity (integer, must be > 0)
   - created_at (timestamp, defaults to now)

2. 'registrations' table with:
   - id (UUID, primary key)
   - event_id (UUID, foreign key to events)
   - attendee_name (text, required)
   - attendee_email (text, required)
   - registration_date (timestamp, defaults to now)

Include CASCADE deletion for foreign key.
Enable UUID extension."
```

---

## 4. CRUD Operations

**Time**: 30 minutes

### 4.1 What is CRUD?

**CRUD** = Create, Read, Update, Delete (basic database operations)

| Operation | SQL | Supabase JS |
|-----------|-----|-------------|
| **Create** | `INSERT` | `.insert()` |
| **Read** | `SELECT` | `.select()` |
| **Update** | `UPDATE` | `.update()` |
| **Delete** | `DELETE** | `.delete()` |

### 4.2 Initialize Supabase Client

**Create** `lib/supabase.ts`:
```typescript
import { createClient } from '@supabase/supabase-js';

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!;
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!;

export const supabase = createClient(supabaseUrl, supabaseAnonKey);
```

### 4.3 Create (Insert)

```typescript
async function createEvent(eventData) {
  const { data, error } = await supabase
    .from('events')
    .insert([
      {
        title: 'Tech Meetup',
        description: 'Monthly tech networking',
        venue: 'Community Center',
        event_date: '2026-03-15',
        capacity: 50,
      },
    ])
    .select();
  
  if (error) console.error('Error:', error);
  return data;
}
```

### 4.4 Read (Select)

```typescript
// Get all events
async function getEvents() {
  const { data, error } = await supabase
    .from('events')
    .select('*');
  
  return data;
}

// Get single event
async function getEvent(id: string) {
  const { data, error } = await supabase
    .from('events')
    .select('*')
    .eq('id', id)
    .single();
  
  return data;
}
```

### 4.5 Update

```typescript
async function updateEvent(id: string, updates) {
  const { data, error } = await supabase
    .from('events')
    .update(updates)
    .eq('id', id)
    .select();
  
  return data;
}
```

### 4.6 Delete

```typescript
async function deleteEvent(id: string) {
  const { error } = await supabase
    .from('events')
    .delete()
    .eq('id', id);
  
  if (error) console.error('Error:', error);
}
```

---

## 5. Break

**Time**: 15 minutes

---

## 6. Hands-On: Build EventHub Part 1

**Time**: 40 minutes

### Activity: Set Up EventHub Database

**Step 1**: Create Supabase project (see Section 2.2)

**Step 2**: Create tables
1. Go to SQL Editor in Supabase
2. Paste AI-generated SQL from Section 3.3
3. Run query

**Step 3**: Verify tables
1. Go to Table Editor
2. Confirm `events` and `registrations` tables exist

**Step 4**: Insert test data
```sql
INSERT INTO events (title, description, venue, event_date, capacity) VALUES
('Tech Meetup', 'Monthly tech networking event', 'Community Center', '2026-03-15', 50),
('Workshop: React Basics', 'Learn React from scratch', 'Training Room A', '2026-03-20', 25),
('Startup Pitch Night', 'Watch founders pitch their ideas', 'Innovation Hub', '2026-03-25', 100);
```

**Step 5**: Create Next.js app
```bash
npx create-next-app@latest eventhub
cd eventhub
npm install @supabase/supabase-js
```

**Step 6**: Configure environment
1. Create `.env.local`
2. Add your Supabase credentials

**Step 7**: Create Supabase client
Create `lib/supabase.ts` (see Section 4.2)

---

## 7. Capstone Guidance

**Time**: 20 minutes

### 7.1 Capstone Overview

**EventHub**: Event ticketing platform with 2 core features

**Feature 1: Event Management** (Lesson 5 focus)
- Create event
- List events
- Edit event
- Delete event

**Feature 2: Registration + Analytics** (Lesson 6 focus)
- Register attendee
- View registrations per event
- Dashboard with metrics

### 7.2 Technical Spec Template

**Before coding**, write a spec (see Lesson 2):

```markdown
# EventHub - Technical Specification

## 1. Overview
Event ticketing for small events (10-200 attendees)

## 2. Features
- Feature 1: Event CRUD
- Feature 2: Registrations + Dashboard

## 3. Tech Stack
- Frontend: Next.js 15, React, Tailwind
- Database: Supabase (PostgreSQL)
- Deployment: Vercel

## 4. Database Schema
[Copy from Section 3.2]

## 5. Pages
- `/` - Event listing
- `/events/new` - Create event
- `/events/[id]` - Event detail
- `/events/[id]/edit` - Edit event
- `/dashboard` - Analytics

## 6. User Stories
[Write 3-5 stories]
```

### 7.3 Implementation Plan

**Lesson 5-6 (Between sessions)**:
1. Set up Supabase ✅ (today)
2. Build Feature 1: Event Management
3. Build Feature 2: Registrations
4. Deploy to Vercel
5. Test and debug

---

## 8. Summary

### Today We Learned

✅ **Databases**:
- Why databases matter
- Relational model
- Tables and relationships

✅ **Supabase**:
- Project creation
- Environment variables
- SQL editor

✅ **Database Design**:
- EventHub schema
- Foreign keys
- Data types

✅ **CRUD**:
- Create, Read, Update, Delete
- Supabase JS client
- Error handling

### Next Lesson: Complete EventHub

In **Lesson 6**, you will:
- Implement Feature 2 (registrations)
- Build analytics dashboard
- Deploy to production (Vercel)
- Final testing and verification

### Preparation for Lesson 6

- [ ] Complete Feature 1 (Event CRUD)
- [ ] Test all CRUD operations
- [ ] Prepare deployment questions

---

**End of Lesson 5** 🚀

**Homework**: Work on EventHub capstone. Come to Lesson 6 with Feature 1 complete!
