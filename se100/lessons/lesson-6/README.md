# Lesson 6: Production Deployment & Capstone Completion

**SE100: AI-Assisted Web Development**
**Duration**: 3 hours + 15 minute break

---

## Learning Outcomes

1. Complete EventHub capstone project
2. Deploy full-stack application to production (Vercel)
3. Verify end-to-end functionality

---

## Table of Contents

1. [Capstone Progress Check](#1-capstone-progress-check)
2. [Feature 2: Registration System](#2-feature-2-registration-system)
3. [Analytics Dashboard](#3-analytics-dashboard)
4. [Deployment to Vercel](#4-deployment-to-vercel)
5. [Break](#5-break)
6. [Testing & Verification](#6-testing--verification)
7. [Course Wrap-Up](#7-course-wrap-up)

---

## 1. Capstone Progress Check

**Time**: 15 minutes

### Feature 1 Status Check

**You should have completed**:
- [ ] Supabase project created
- [ ] Tables created (events, registrations)
- [ ] Event listing page (`/`)
- [ ] Create event form (`/events/new`)
- [ ] Event detail page (`/events/[id]`)
- [ ] Edit event page (`/events/[id]/edit`)
- [ ] Delete event functionality

**If incomplete**: Use this time to catch up with AI assistance.

---

## 2. Feature 2: Registration System

**Time**: 40 minutes

### 2.1 Registration Data Flow

```
User clicks "Register" on event page
        ↓
Fills form (name, email)
        ↓
Submits form
        ↓
App checks: Is event full?
        ↓
      No        Yes
      ↓          ↓
Insert     Show "Fully
registration  Booked"
        ↓
Show success + updated count
```

### 2.2 Registration Form Component

```jsx
// components/RegistrationForm.tsx
'use client';

import { useState } from 'react';
import { supabase } from '@/lib/supabase';

export default function RegistrationForm({ eventId, currentRegistrations, capacity }) {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [loading, setLoading] = useState(false);
  const [message, setMessage] = useState('');

  const isFull = currentRegistrations >= capacity;

  async function handleSubmit(e) {
    e.preventDefault();
    setLoading(true);

    // Check capacity
    if (isFull) {
      setMessage('This event is fully booked!');
      setLoading(false);
      return;
    }

    // Insert registration
    const { error } = await supabase
      .from('registrations')
      .insert([
        { event_id: eventId, attendee_name: name, attendee_email: email },
      ]);

    if (error) {
      setMessage('Error registering. Please try again.');
    } else {
      setMessage('Registration successful!');
      setName('');
      setEmail('');
    }

    setLoading(false);
  }

  return (
    <form onSubmit={handleSubmit} className="registration-form">
      <h3>Register for this Event</h3>
      
      <input
        type="text"
        placeholder="Your Name"
        value={name}
        onChange={(e) => setName(e.target.value)}
        required
        disabled={loading || isFull}
      />
      
      <input
        type="email"
        placeholder="Your Email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        required
        disabled={loading || isFull}
      />
      
      <button type="submit" disabled={loading || isFull}>
        {loading ? 'Registering...' : isFull ? 'Fully Booked' : 'Register'}
      </button>
      
      {message && <p className="message">{message}</p>}
    </form>
  );
}
```

### 2.3 Update Event Detail Page

```jsx
// app/events/[id]/page.tsx
import { supabase } from '@/lib/supabase';
import RegistrationForm from '@/components/RegistrationForm';

export default async function EventDetail({ params }) {
  const { data: event } = await supabase
    .from('events')
    .select('*, registrations(count)')
    .eq('id', params.id)
    .single();

  const registrationCount = event.registrations?.[0]?.count || 0;

  return (
    <div>
      <h1>{event.title}</h1>
      <p>{event.description}</p>
      <p>Venue: {event.venue}</p>
      <p>Date: {event.event_date}</p>
      <p>Registered: {registrationCount} / {event.capacity}</p>
      
      <RegistrationForm
        eventId={event.id}
        currentRegistrations={registrationCount}
        capacity={event.capacity}
      />
    </div>
  );
}
```

---

## 3. Analytics Dashboard

**Time**: 30 minutes

### 3.1 Dashboard Metrics

**Display**:
- Total events
- Total registrations
- Upcoming events

### 3.2 Dashboard Page

```jsx
// app/dashboard/page.tsx
import { supabase } from '@/lib/supabase';
import { notFound } from 'next/navigation';

async function getMetrics() {
  const [{ count: totalEvents }, { count: totalRegistrations }] = await Promise.all([
    supabase.from('events').select('*', { count: 'exact', head: true }),
    supabase.from('registrations').select('*', { count: 'exact', head: true }),
  ]);

  const { data: upcomingEvents } = await supabase
    .from('events')
    .select('*')
    .gte('event_date', new Date().toISOString())
    .order('event_date', { ascending: true });

  return { totalEvents, totalRegistrations, upcomingEvents };
}

export default async function Dashboard() {
  const metrics = await getMetrics();

  return (
    <div>
      <h1>EventHub Dashboard</h1>
      
      <div className="metrics">
        <div className="metric-card">
          <h3>Total Events</h3>
          <p className="metric-value">{metrics.totalEvents || 0}</p>
        </div>
        
        <div className="metric-card">
          <h3>Total Registrations</h3>
          <p className="metric-value">{metrics.totalRegistrations || 0}</p>
        </div>
        
        <div className="metric-card">
          <h3>Upcoming Events</h3>
          <p className="metric-value">{metrics.upcomingEvents?.length || 0}</p>
        </div>
      </div>
      
      <h2>Upcoming Events</h2>
      <ul>
        {metrics.upcomingEvents?.map((event) => (
          <li key={event.id}>
            {event.title} - {event.event_date}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

## 4. Deployment to Vercel

**Time**: 25 minutes

### 4.1 What is Vercel?

**Vercel** = Platform for deploying Next.js apps (created by Next.js team)

**Benefits**:
- Zero configuration
- Automatic HTTPS
- Global CDN
- Preview deployments
- Free tier for hobby projects

### 4.2 Deploy Steps

**Step 1**: Push code to GitHub
```bash
git init
git add .
git commit -m "Initial commit: EventHub MVP"
git remote add origin https://github.com/yourusername/eventhub.git
git push -u origin main
```

**Step 2**: Connect to Vercel
1. Go to [vercel.com](https://vercel.com)
2. Sign in with GitHub
3. Click "Add New..." → "Project"
4. Import your `eventhub` repo

**Step 3**: Configure environment variables
In Vercel project settings:
1. Go to Settings → Environment Variables
2. Add:
   ```
   NEXT_PUBLIC_SUPABASE_URL = [your Supabase URL]
   NEXT_PUBLIC_SUPABASE_ANON_KEY = [your Supabase key]
   ```
3. Apply to Production, Preview, Development

**Step 4**: Deploy
1. Click "Deploy"
2. Wait ~2 minutes
3. Visit generated URL: `https://eventhub-xxx.vercel.app`

### 4.3 Verify Production

**Test in production**:
- [ ] Create event works
- [ ] List events works
- [ ] Edit event works
- [ ] Delete event works
- [ ] Registration works
- [ ] Dashboard loads

---

## 5. Break

**Time**: 15 minutes

---

## 6. Testing & Verification

**Time**: 40 minutes

### 6.1 Integration Checklist

**Database Connection**:
- [ ] Supabase client initialized
- [ ] Environment variables configured
- [ ] Can query events table
- [ ] Can insert events
- [ ] Can update events
- [ ] Can delete events
- [ ] Can query registrations
- [ ] Can insert registrations

**Feature Integration**:
- [ ] Event creation → appears in list
- [ ] Event edit → updates list
- [ ] Event delete → removes from list
- [ ] Registration → count updates
- [ ] Dashboard → shows correct metrics

**Navigation**:
- [ ] All routes work (`/`, `/events/new`, `/events/[id]`, `/dashboard`)
- [ ] Links navigate correctly
- [ ] Back/forward buttons work

### 6.2 Edge Cases to Test

**Event Management**:
- Create event with empty title → Should fail validation
- Create event with negative capacity → Should fail
- Edit event to past date → Should work (no restriction)
- Delete event with registrations → Should cascade delete registrations

**Registration**:
- Register with empty name/email → Should fail
- Register for full event → Should show "Fully Booked"
- Register twice with same email → Should allow (no uniqueness constraint)

---

## 7. Course Wrap-Up

**Time**: 30 minutes

### 7.1 What We Built

**Week 1-2 (Lessons 1-2)**:
- Landing page with AI prototyping
- Git version control
- JavaScript fundamentals
- AI IDE workflow

**Week 3 (Lessons 3-4)**:
- React & Next.js components
- API integration
- SSR vs CSR understanding

**Week 4-5 (Lessons 5-6)**:
- Database design (Supabase)
- CRUD operations
- Full-stack deployment

**Final Product**: EventHub - A working event ticketing platform

### 7.2 Key Skills Learned

**Technical Skills**:
- ✅ HTML/CSS code reading (Glass Box verification)
- ✅ Prompt engineering (RTCO framework)
- ✅ Git workflow (commit discipline)
- ✅ React components and hooks (useState, useEffect)
- ✅ Next.js routing and SSR
- ✅ Database design and CRUD
- ✅ API integration
- ✅ Production deployment

**Professional Skills**:
- ✅ Spec-driven development
- ✅ AI-assisted debugging
- ✅ Code verification and understanding
- ✅ Rapid prototyping

### 7.3 Portfolio & Next Steps

**Your Portfolio Now Contains**:
1. AI-generated landing page (Lesson 1)
2. JavaScript programs (Lesson 2)
3. React components (Lesson 3)
4. API-integrated app (Lesson 4)
5. **Full-stack SaaS app** (Lessons 5-6) ⭐

**Next Steps**:
1. **Enhance EventHub**:
   - Add image uploads for events
   - Implement user authentication
   - Add email notifications
   - Create admin dashboard

2. **Build Your Own Projects**:
   - Apply the same tech stack
   - Use AI-assisted workflow
   - Ship to production

3. **Continue Learning**:
   - SE200: Advanced full-stack concepts
   - Security best practices
   - Testing (Jest, Cypress)
   - Performance optimization

### 7.4 Resources

**Documentation**:
- [Next.js Docs](https://nextjs.org/docs)
- [React Docs](https://react.dev)
- [Supabase Docs](https://supabase.com/docs)
- [Vercel Docs](https://vercel.com/docs)

**AI Tools**:
- [Cursor](https://cursor.com)
- [Bolt.new](https://bolt.new)
- [v0.dev](https://v0.dev)

**Community**:
- Discord/Slack: [Course link]
- GitHub: [Course repo]

### 7.5 Thank You!

**Congratulations** on completing SE100!

You've proven that you can:
- Think architecturally (not just syntactically)
- Ship real products (not just tutorials)
- Leverage AI as a force multiplier

**The future belongs to those who can ship.** You're now ready to build.

---

## Final Checklist

Before leaving today:

- [ ] EventHub deployed to Vercel
- [ ] All features tested in production
- [ ] GitHub repo updated with final code
- [ ] README.md in repo with:
  - Project description
  - Live demo URL
  - Setup instructions
- [ ] Celebrate! 🎉

---

**End of Lesson 6** 🚀

**End of SE100: AI-Assisted Web Development**

**You did it! Now go build something amazing.**
