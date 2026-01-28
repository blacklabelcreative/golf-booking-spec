# Indoor Golf Simulator Booking Platform

> **Purpose:** A membership-based bay booking system for indoor golf simulator bars. Members login, add guests, and reserve simulator time.

---

## Table of Contents
1. [Overview](#overview)
2. [Competitive Landscape](#competitive-landscape)
3. [Core Features (MVP)](#core-features-mvp)
4. [Extended Features](#extended-features)
5. [User Roles](#user-roles)
6. [Data Model](#data-model)
7. [UI/UX Design](#uiux-design)
8. [Tech Stack](#tech-stack)
9. [Stripe Integration](#stripe-integration)
10. [Keyfob Access Control](#keyfob-access-control)
11. [Implementation Plan](#implementation-plan)
12. [Business Rules](#business-rules)

---

## Overview

### The Business
An indoor golf simulator bar with multiple bays (simulator rooms). Members pay for access and can book time slots. They can bring guests.

### Core Requirements (MVP)
1. **Member Authentication** — Login/signup for members
2. **Bay Booking** — Reserve time slots for simulator bays
3. **Guest Management** — Add guest names to reservations
4. **Responsive Design** — Works perfectly on phone, tablet, desktop

### Tech Stack
- **Frontend:** Next.js 14+ (App Router)
- **Database:** Supabase (PostgreSQL + Auth + RLS)
- **Hosting:** Vercel
- **Repo:** GitHub
- **Payments:** Stripe (future)
- **Access Control:** Keyfob integration (future)

---

## Competitive Landscape

### Existing Solutions

| Platform | Pricing | Pros | Cons |
|----------|---------|------|------|
| **Birrdi** | $0.25-0.75/booking | Built for golf sims, launch monitor integration | Per-booking fees add up, USD only |
| **Golf O'Clock** | Custom | Smart scheduling, gap optimization | Overkill for simple membership bar |
| **AllBooked** | ~$99/mo | Clean UI, embeddable | Generic, not golf-specific |
| **Clubspeed** | Enterprise | Full venue management | Way too complex, expensive |
| **GymMaster** | $99+/mo | Membership + booking | Gym-focused, awkward for golf |
| **SportsCarnival** | Custom | Multi-activity support | Complex setup |

### Why Build Custom?
1. **No per-booking fees** — Birrdi charges $0.25-0.75 per booking
2. **Ownership** — They own their data and system
3. **Simplicity** — Most platforms are bloated for this use case
4. **Customization** — Can add features specific to their bar
5. **Cost** — One-time build vs. ongoing SaaS fees

---

## Core Features (MVP)

### 1. Member Authentication
- Email/password signup and login
- Email verification
- Password reset
- Profile management (name, phone, photo)
- Member since date

### 2. Bay/Simulator Management (Admin)
- Add/edit/remove bays
- Bay names (e.g., "Bay 1", "The Eagle Room")
- Bay capacity (max players)
- Bay status (active, maintenance, closed)
- Bay amenities/notes

### 3. Booking Calendar
- Visual weekly/daily calendar view
- Real-time availability
- Select bay → select time slot → confirm
- Time slot duration options (1hr, 2hr, etc.)
- Operating hours enforcement
- Blackout dates (holidays, private events)

### 4. Reservation Management
- Create booking with date, time, bay, duration
- Add guest names (up to bay capacity)
- View upcoming reservations
- View past reservations
- Cancel reservation (with policy enforcement)
- Modify reservation (if allowed)

### 5. Guest Management
- Add guest names to reservation
- Guest count validation against bay capacity
- Optional: Save frequent guests for quick add
- No guest accounts needed (names only)

### 6. Admin Dashboard
- View all bookings (calendar + list)
- Member management (view, edit, deactivate)
- Bay management
- Booking rules configuration
- Basic analytics (bookings per day/week, popular times)

### 7. Notifications
- Booking confirmation email
- Reminder email (24h before)
- Cancellation confirmation
- Admin alerts for new bookings

---

## Extended Features

### Phase 2: Billing & Membership

#### Stripe Integration
- **Membership Plans**
  - Monthly recurring billing
  - Multiple tiers (Basic, Premium, VIP)
  - Annual discount option
- **Pay-Per-Use**
  - Charge per booking (non-members or overage)
  - Guest fees
- **Deposits**
  - Hold card on file
  - Charge no-show fees
- **Credits System**
  - Prepaid hours/credits
  - Rollover rules

#### Membership Tiers Example
| Tier | Monthly | Included Hours | Guest Fee | Perks |
|------|---------|----------------|-----------|-------|
| Basic | $99 | 4 hrs | $15/guest | — |
| Premium | $199 | 10 hrs | $10/guest | Priority booking |
| VIP | $349 | Unlimited | Free | 24/7 access, events |

### Phase 3: Access Control

#### Keyfob Integration
- **Supported Systems**
  - Kisi (cloud-based, great API)
  - Salto KS (cloud-based, API available)
  - Brivo (cloud-based)
  - Custom NFC/RFID readers
  
- **How It Works**
  1. Member assigned a keyfob/card number
  2. System syncs active members to access control
  3. Door unlocks only during valid booking window
  4. Optional: Unlock only the booked bay
  
- **Features**
  - Automatic access provisioning
  - Time-based access (only during booking)
  - Access logs
  - Remote unlock (admin)
  - Guest access codes (temporary)

### Phase 4: Advanced Features
- **League Management** — Recurring bookings for leagues
- **Events** — Private events, corporate bookings
- **Waitlist** — Join waitlist for full time slots
- **Check-in Kiosk** — Tablet at entrance
- **Launch Monitor Integration** — Auto-start Trackman/GC Quad
- **F&B Integration** — Order food/drinks from bay
- **Loyalty Program** — Points, rewards
- **Referral Program** — Member referral credits
- **Mobile App** — Native iOS/Android (later)

---

## User Roles

### Member
- Create/manage own account
- Book bays (within membership limits)
- Add guests to bookings
- View own booking history
- Manage payment methods
- Cancel/modify own bookings

### Admin
- All member abilities
- View/manage all members
- View/manage all bookings
- Configure bays and availability
- Set pricing and rules
- View analytics
- Process refunds
- Manual booking creation

### Super Admin (Owner)
- All admin abilities
- Manage admin users
- Billing/subscription settings
- Access control configuration
- System settings

---

## Data Model

```sql
-- Members (extends Supabase auth.users)
CREATE TABLE members (
  id UUID PRIMARY KEY REFERENCES auth.users(id),
  email TEXT NOT NULL,
  full_name TEXT NOT NULL,
  phone TEXT,
  avatar_url TEXT,
  membership_tier TEXT DEFAULT 'basic', -- 'basic', 'premium', 'vip', 'none'
  membership_status TEXT DEFAULT 'active', -- 'active', 'paused', 'cancelled', 'expired'
  stripe_customer_id TEXT,
  keyfob_id TEXT, -- for access control
  notes TEXT, -- admin notes
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Bays (simulator rooms)
CREATE TABLE bays (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL, -- "Bay 1", "The Eagle Room"
  description TEXT,
  capacity INTEGER DEFAULT 6, -- max players
  status TEXT DEFAULT 'active', -- 'active', 'maintenance', 'closed'
  amenities TEXT[], -- ['65" TV', 'TrackMan', 'Lounge seating']
  sort_order INTEGER DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Bookings
CREATE TABLE bookings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  member_id UUID REFERENCES members(id) NOT NULL,
  bay_id UUID REFERENCES bays(id) NOT NULL,
  start_time TIMESTAMPTZ NOT NULL,
  end_time TIMESTAMPTZ NOT NULL,
  status TEXT DEFAULT 'confirmed', -- 'confirmed', 'cancelled', 'completed', 'no_show'
  guest_count INTEGER DEFAULT 0,
  notes TEXT,
  cancelled_at TIMESTAMPTZ,
  cancellation_reason TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  
  -- Prevent overlapping bookings
  CONSTRAINT no_overlap EXCLUDE USING gist (
    bay_id WITH =,
    tstzrange(start_time, end_time) WITH &&
  ) WHERE (status = 'confirmed')
);

-- Booking Guests
CREATE TABLE booking_guests (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  booking_id UUID REFERENCES bookings(id) ON DELETE CASCADE,
  guest_name TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Saved Guests (frequent guests for quick add)
CREATE TABLE saved_guests (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  member_id UUID REFERENCES members(id) ON DELETE CASCADE,
  guest_name TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(member_id, guest_name)
);

-- Operating Hours
CREATE TABLE operating_hours (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  day_of_week INTEGER NOT NULL, -- 0=Sunday, 6=Saturday
  open_time TIME NOT NULL,
  close_time TIME NOT NULL,
  is_closed BOOLEAN DEFAULT FALSE
);

-- Blackout Dates (holidays, private events)
CREATE TABLE blackout_dates (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  date DATE NOT NULL,
  reason TEXT,
  all_day BOOLEAN DEFAULT TRUE,
  start_time TIME,
  end_time TIME,
  bay_id UUID REFERENCES bays(id), -- NULL = all bays
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Booking Rules
CREATE TABLE booking_rules (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  key TEXT UNIQUE NOT NULL,
  value JSONB NOT NULL,
  description TEXT
);

-- Default rules:
-- min_booking_duration: 60 (minutes)
-- max_booking_duration: 240 (minutes)
-- booking_increment: 30 (minutes)
-- advance_booking_days: 14
-- cancellation_window_hours: 24
-- max_guests_per_booking: 5
-- member_booking_limit_per_week: 10

-- Admin Users
CREATE TABLE admins (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id),
  role TEXT DEFAULT 'admin', -- 'admin', 'super_admin'
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Audit Log
CREATE TABLE audit_log (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID,
  action TEXT NOT NULL,
  resource_type TEXT,
  resource_id UUID,
  details JSONB,
  ip_address TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- FUTURE: Membership/Billing
CREATE TABLE membership_plans (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  tier TEXT NOT NULL, -- 'basic', 'premium', 'vip'
  price_monthly DECIMAL(10,2),
  price_annual DECIMAL(10,2),
  included_hours INTEGER, -- NULL = unlimited
  guest_fee DECIMAL(10,2),
  features JSONB,
  stripe_price_id_monthly TEXT,
  stripe_price_id_annual TEXT,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE member_subscriptions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  member_id UUID REFERENCES members(id),
  plan_id UUID REFERENCES membership_plans(id),
  stripe_subscription_id TEXT,
  status TEXT, -- 'active', 'past_due', 'cancelled'
  current_period_start TIMESTAMPTZ,
  current_period_end TIMESTAMPTZ,
  hours_used_this_period INTEGER DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- FUTURE: Access Control
CREATE TABLE access_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  member_id UUID REFERENCES members(id),
  keyfob_id TEXT,
  access_point TEXT, -- 'front_door', 'bay_1', etc.
  action TEXT, -- 'unlock', 'denied'
  reason TEXT, -- 'valid_booking', 'no_booking', 'outside_hours'
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Row Level Security (RLS)

```sql
-- Members can only see/edit their own profile
CREATE POLICY "Members can view own profile"
  ON members FOR SELECT
  USING (auth.uid() = id);

CREATE POLICY "Members can update own profile"
  ON members FOR UPDATE
  USING (auth.uid() = id);

-- Members can view all bays
CREATE POLICY "Anyone can view active bays"
  ON bays FOR SELECT
  USING (status = 'active');

-- Members can view all confirmed bookings (for availability)
CREATE POLICY "Members can view confirmed bookings"
  ON bookings FOR SELECT
  USING (status = 'confirmed');

-- Members can only create/edit/delete their own bookings
CREATE POLICY "Members can create own bookings"
  ON bookings FOR INSERT
  WITH CHECK (auth.uid() = member_id);

CREATE POLICY "Members can update own bookings"
  ON bookings FOR UPDATE
  USING (auth.uid() = member_id);

-- Admins can do everything (via service role or admin check)
```

---

## UI/UX Design

### Design Principles
- **Mobile-first** — Most bookings from phones
- **Dark mode** — Matches bar atmosphere
- **Fast** — One-tap booking when possible
- **Clear** — Obvious availability, no confusion

### Key Screens

#### 1. Login/Signup
```
┌─────────────────────────────┐
│                             │
│      [LOGO]                 │
│      Club Name              │
│                             │
│  ┌───────────────────────┐  │
│  │ Email                 │  │
│  └───────────────────────┘  │
│  ┌───────────────────────┐  │
│  │ Password              │  │
│  └───────────────────────┘  │
│                             │
│  [      Sign In        ]    │
│                             │
│  Forgot password?           │
│  Don't have an account?     │
│                             │
└─────────────────────────────┘
```

#### 2. Home / Book Now
```
┌─────────────────────────────┐
│ ≡  Club Name        [Avatar]│
├─────────────────────────────┤
│                             │
│  Welcome back, John!        │
│                             │
│  YOUR NEXT BOOKING          │
│  ┌───────────────────────┐  │
│  │ Tomorrow, 7:00 PM     │  │
│  │ Bay 2 • 2 hours       │  │
│  │ 3 guests              │  │
│  │ [View] [Cancel]       │  │
│  └───────────────────────┘  │
│                             │
│  [    Book a Bay    ]       │
│                             │
│  QUICK BOOK                 │
│  ┌─────┐ ┌─────┐ ┌─────┐   │
│  │Today│ │ Tom │ │ Sat │   │
│  │ 3pm │ │ 6pm │ │ 2pm │   │
│  └─────┘ └─────┘ └─────┘   │
│                             │
└─────────────────────────────┘
```

#### 3. Booking Calendar
```
┌─────────────────────────────┐
│ ← Book a Bay                │
├─────────────────────────────┤
│                             │
│  ◀ January 2026 ▶           │
│  S  M  T  W  T  F  S        │
│     1  2  3  4  5  6        │
│  7  8  9 10 11 12 13        │
│ 14 15 16 17 18 19 20        │
│ 21 22 23 24 25 [26] 27      │
│ 28 29 30 31                 │
│                             │
│  AVAILABLE TIMES            │
│  Bay 1    Bay 2    Bay 3    │
│  ┌─────┐  ┌─────┐  ┌─────┐  │
│  │10am │  │10am │  │ --- │  │
│  │11am │  │ --- │  │11am │  │
│  │12pm │  │12pm │  │12pm │  │
│  │ --- │  │ 1pm │  │ 1pm │  │
│  │ 2pm │  │ 2pm │  │ --- │  │
│  └─────┘  └─────┘  └─────┘  │
│                             │
└─────────────────────────────┘
```

#### 4. Booking Details
```
┌─────────────────────────────┐
│ ← Confirm Booking           │
├─────────────────────────────┤
│                             │
│  BAY 2                      │
│  Saturday, Jan 26           │
│  2:00 PM - 4:00 PM          │
│                             │
│  DURATION                   │
│  [1hr] [2hr] [3hr] [4hr]    │
│                             │
│  GUESTS                     │
│  ┌───────────────────────┐  │
│  │ + Add guest name      │  │
│  └───────────────────────┘  │
│  • Mike Johnson        [x]  │
│  • Sarah Smith         [x]  │
│                             │
│  SAVED GUESTS               │
│  [Tom] [Dave] [Lisa]        │
│                             │
│  ─────────────────────────  │
│  Members: 1                 │
│  Guests: 2                  │
│  Total: 3 / 6 capacity      │
│                             │
│  [    Confirm Booking   ]   │
│                             │
└─────────────────────────────┘
```

#### 5. My Bookings
```
┌─────────────────────────────┐
│ My Bookings                 │
├─────────────────────────────┤
│  [Upcoming] [Past]          │
│                             │
│  TOMORROW                   │
│  ┌───────────────────────┐  │
│  │ 7:00 PM - 9:00 PM     │  │
│  │ Bay 2                 │  │
│  │ 👤 You + 3 guests     │  │
│  │ [Modify] [Cancel]     │  │
│  └───────────────────────┘  │
│                             │
│  SATURDAY, JAN 26           │
│  ┌───────────────────────┐  │
│  │ 2:00 PM - 4:00 PM     │  │
│  │ Bay 1                 │  │
│  │ 👤 You + 1 guest      │  │
│  │ [Modify] [Cancel]     │  │
│  └───────────────────────┘  │
│                             │
└─────────────────────────────┘
```

#### 6. Admin Dashboard
```
┌─────────────────────────────────────────────────┐
│ Admin Dashboard                         [Logout]│
├─────────────────────────────────────────────────┤
│                                                 │
│  TODAY'S BOOKINGS                               │
│  ┌─────────────────────────────────────────┐   │
│  │ TIME     BAY 1    BAY 2    BAY 3        │   │
│  │ 10:00    John D.  ------   Mike S.      │   │
│  │ 11:00    John D.  Sarah K. Mike S.      │   │
│  │ 12:00    ------   Sarah K. ------       │   │
│  │ 1:00     MAINT.   ------   Tom R.       │   │
│  │ 2:00     MAINT.   Lisa M.  Tom R.       │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐        │
│  │ BOOKINGS │ │ MEMBERS  │ │ REVENUE  │        │
│  │    24    │ │   156    │ │  $4,250  │        │
│  │ this week│ │  active  │ │ this mo  │        │
│  └──────────┘ └──────────┘ └──────────┘        │
│                                                 │
│  [+ Manual Booking]  [Manage Members]  [Bays]  │
│                                                 │
└─────────────────────────────────────────────────┘
```

---

## Tech Stack

### Frontend
```
Next.js 14+ (App Router)
├── TypeScript
├── Tailwind CSS
├── shadcn/ui components
├── React Query (data fetching)
├── React Hook Form (forms)
├── Zod (validation)
├── date-fns (date handling)
└── Lucide React (icons)
```

### Backend
```
Supabase
├── PostgreSQL database
├── Auth (email/password)
├── Row Level Security
├── Edge Functions (if needed)
├── Realtime (live updates)
└── Storage (avatars)
```

### Infrastructure
```
Vercel
├── Edge runtime
├── Automatic deployments
├── Preview deployments
├── Analytics
└── Edge caching
```

### Project Structure
```
golf-booking/
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   ├── signup/
│   │   └── forgot-password/
│   ├── (member)/
│   │   ├── page.tsx (home/dashboard)
│   │   ├── book/
│   │   ├── bookings/
│   │   └── profile/
│   ├── (admin)/
│   │   ├── dashboard/
│   │   ├── members/
│   │   ├── bookings/
│   │   ├── bays/
│   │   └── settings/
│   ├── layout.tsx
│   └── globals.css
├── components/
│   ├── ui/ (shadcn)
│   ├── booking/
│   ├── calendar/
│   └── admin/
├── lib/
│   ├── supabase/
│   ├── utils.ts
│   └── validations.ts
├── hooks/
├── types/
└── public/
```

---

## Stripe Integration

### Setup
1. Create Stripe account
2. Create Products and Prices for membership tiers
3. Set up Customer Portal for self-service
4. Configure webhooks for subscription events

### Key Features
- **Subscriptions** — Monthly/annual membership billing
- **Customer Portal** — Members manage their own billing
- **Payment Methods** — Save cards for future charges
- **Invoices** — Automatic invoicing
- **Webhooks** — Sync subscription status to database

### Implementation
```typescript
// lib/stripe.ts
import Stripe from 'stripe';

export const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

// Create checkout session for new subscription
export async function createCheckoutSession(memberId: string, priceId: string) {
  const session = await stripe.checkout.sessions.create({
    customer: member.stripe_customer_id,
    mode: 'subscription',
    payment_method_types: ['card'],
    line_items: [{ price: priceId, quantity: 1 }],
    success_url: `${process.env.NEXT_PUBLIC_URL}/membership/success`,
    cancel_url: `${process.env.NEXT_PUBLIC_URL}/membership`,
  });
  return session;
}

// Webhook handler
export async function handleWebhook(event: Stripe.Event) {
  switch (event.type) {
    case 'customer.subscription.created':
    case 'customer.subscription.updated':
      // Update member subscription status in database
      break;
    case 'customer.subscription.deleted':
      // Mark subscription as cancelled
      break;
    case 'invoice.payment_failed':
      // Handle failed payment
      break;
  }
}
```

### Webhook Events to Handle
- `customer.subscription.created`
- `customer.subscription.updated`
- `customer.subscription.deleted`
- `invoice.payment_succeeded`
- `invoice.payment_failed`

---

## Keyfob Access Control

### Recommended Systems

#### Option 1: Kisi (Recommended)
- **Pros:** Great API, cloud-based, easy integration
- **Cons:** ~$10/door/month + hardware
- **API:** REST API with webhooks
- **Hardware:** ~$400/door controller

#### Option 2: Salto KS
- **Pros:** Robust, good for multiple doors
- **Cons:** More expensive, complex setup
- **API:** Available but requires partnership

#### Option 3: Custom (Budget)
- **Pros:** Cheapest, full control
- **Cons:** More development work
- **Hardware:** ESP32 + RC522 reader (~$30/door)

### Integration Flow
```
1. Member signs up → Create in access system
2. Keyfob assigned → Link to member record
3. Booking created → Grant time-based access
4. Booking time arrives → Door unlocks for member
5. Booking ends → Access revoked
6. Member cancelled → Remove all access
```

### Kisi Integration Example
```typescript
// lib/kisi.ts
const KISI_API = 'https://api.kisi.io';

export async function createKisiMember(member: Member) {
  const response = await fetch(`${KISI_API}/members`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${process.env.KISI_API_KEY}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      member: {
        name: member.full_name,
        email: member.email,
      }
    }),
  });
  return response.json();
}

export async function grantTimeBasedAccess(
  memberId: string, 
  lockId: string,
  startTime: Date,
  endTime: Date
) {
  // Create time-restricted access
  const response = await fetch(`${KISI_API}/shares`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${process.env.KISI_API_KEY}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      share: {
        member_id: memberId,
        lock_id: lockId,
        starts_at: startTime.toISOString(),
        ends_at: endTime.toISOString(),
      }
    }),
  });
  return response.json();
}
```

---

## Implementation Plan

### Phase 1: MVP (2-3 weeks)
**Goal:** Basic booking system

Week 1:
- [ ] Project setup (Next.js, Supabase, Vercel)
- [ ] Database schema and RLS policies
- [ ] Auth (signup, login, password reset)
- [ ] Member profile page

Week 2:
- [ ] Bay management (admin)
- [ ] Booking calendar UI
- [ ] Create booking flow
- [ ] Guest management

Week 3:
- [ ] My bookings page
- [ ] Booking modifications/cancellations
- [ ] Admin dashboard (basic)
- [ ] Email notifications
- [ ] Testing and polish

### Phase 2: Billing (2 weeks)
- [ ] Stripe integration
- [ ] Membership plans setup
- [ ] Checkout flow
- [ ] Customer portal
- [ ] Webhook handlers
- [ ] Usage tracking

### Phase 3: Access Control (1-2 weeks)
- [ ] Kisi (or chosen system) integration
- [ ] Member keyfob assignment
- [ ] Automatic access provisioning
- [ ] Time-based access rules
- [ ] Access logs

### Phase 4: Polish (1 week)
- [ ] Analytics dashboard
- [ ] Advanced admin features
- [ ] Performance optimization
- [ ] Documentation

---

## Business Rules

### Booking Rules (Configurable)
| Rule | Default | Description |
|------|---------|-------------|
| Min duration | 1 hour | Minimum booking length |
| Max duration | 4 hours | Maximum booking length |
| Booking increment | 30 min | Time slot intervals |
| Advance booking | 14 days | How far ahead can book |
| Cancellation window | 24 hours | Free cancellation period |
| Max guests | 5 | Per booking (6 total with member) |
| Weekly limit | 10 hours | Per member (by tier) |

### Cancellation Policy
- **24+ hours before:** Full refund / no penalty
- **12-24 hours before:** 50% fee or credit
- **<12 hours / No-show:** 100% charge

### No-Show Policy
- First no-show: Warning
- Second no-show: $25 fee
- Third no-show: Account review

### Operating Hours (Example)
| Day | Hours |
|-----|-------|
| Monday | 10am - 10pm |
| Tuesday | 10am - 10pm |
| Wednesday | 10am - 10pm |
| Thursday | 10am - 11pm |
| Friday | 10am - 12am |
| Saturday | 9am - 12am |
| Sunday | 9am - 9pm |

---

## Deployment Checklist

### Pre-Launch
- [ ] Environment variables configured
- [ ] Supabase project created
- [ ] Database migrations run
- [ ] RLS policies tested
- [ ] Stripe test mode working
- [ ] Email templates configured
- [ ] Domain connected
- [ ] SSL verified

### Launch
- [ ] Switch Stripe to live mode
- [ ] Verify production environment
- [ ] Test full booking flow
- [ ] Test email delivery
- [ ] Monitor error tracking
- [ ] Create admin accounts

### Post-Launch
- [ ] Monitor analytics
- [ ] Gather user feedback
- [ ] Address bugs
- [ ] Plan Phase 2

---

## Cost Estimate

### Ongoing Costs
| Service | Cost | Notes |
|---------|------|-------|
| Vercel | $0-20/mo | Free tier likely sufficient |
| Supabase | $0-25/mo | Free tier to start |
| Stripe | 2.9% + $0.30 | Per transaction |
| Kisi | ~$10/door/mo | If using access control |
| Domain | ~$15/year | |
| Email (Resend) | $0-20/mo | Free tier likely sufficient |

### Total: $0-75/month + Stripe fees

### One-Time Costs
| Item | Cost |
|------|------|
| Development | Your time or contract |
| Kisi hardware | ~$400/door |
| Keyfobs | ~$5 each |

---

*Document created: 2026-01-28*
*Author: Jordan (AI Assistant)*
