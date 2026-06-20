\`\`\`markdown

\# 🚀 SAFA WEBSITE SOLUTIONS - INFLUENCER OS

\## Complete White-Label Multi-Tenant Web App Blueprint

\*\*Version:\*\* 1.0 | \*\*Last Updated:\*\* June 2026

\*\*Stack:\*\* Vercel + Supabase + Next.js 14 + TypeScript

\*\*Target:\*\* 1000+ Influencer Clients on Free Tier

\---

\## 📋 EXECUTIVE SUMMARY

Safa Website Solutions ek \*\*white-label multi-tenant platform\*\* hai jo Indian influencers ko unki "Digital Zameen" (owned audience + premium website) provide karta hai. Single codebase se hazaron premium websites chalaai ja sakti hain, jisme har influencer ko full ownership feel hoti hai.

\*\*Core Value Proposition:\*\*

\- Influencer: "Mera khud ka premium website, meri audience, mera data"

\- Agency: "Ek codebase, infinite clients, zero hosting cost"

\- Brands: "Verified creator with professional media kit"

\---

\## 🏗️ ARCHITECTURE OVERVIEW

\`\`\`

┌─────────────────────────────────────────────────────────┐

│ CDN / Vercel Edge │

│ (Global distribution, SSL, caching) │

└────────────────────────┬────────────────────────────────┘

│

┌────────────────┼────────────────┐

│ │ │

▼ ▼ ▼

┌──────────────┐ ┌──────────────┐ ┌──────────────┐

│ Public Site │ │ Admin Panel │ │ API Layer │

│ (Tenant UI) │ │ (Creator UI) │ │ (Next.js) │

└──────┬───────┘ └──────┬───────┘ └──────┬───────┘

│ │ │

└─────────────────┼─────────────────┘

│

▼

┌─────────────────────┐

│ Supabase Platform │

│ ┌───────────────┐ │

│ │ PostgreSQL │ │

│ │ (with RLS) │ │

│ └───────────────┘ │

│ ┌───────────────┐ │

│ │ Auth (JWT) │ │

│ └───────────────┘ │

│ ┌───────────────┐ │

│ │ Storage (S3) │ │

│ └───────────────┘ │

│ ┌───────────────┐ │

│ │ Edge Functions│ │

│ └───────────────┘ │

└─────────────────────┘

\`\`\`

\---

\## 🛠️ TECH STACK (With Justification)

| Layer | Technology | Why This? | Free Tier Limit |

|-------|-----------|-----------|-----------------|

| \*\*Frontend\*\* | Next.js 14 (App Router) | SSR/SSG hybrid, SEO-friendly, Vercel-native | Unlimited |

| \*\*Styling\*\* | Tailwind CSS + shadcn/ui | Premium feel, fast development, consistent | Unlimited |

| \*\*Backend\*\* | Next.js API Routes + Supabase | Unified stack, edge-compatible | Included |

| \*\*Database\*\* | Supabase PostgreSQL | RLS built-in, real-time, scalable | 500MB DB |

| \*\*Auth\*\* | Supabase Auth | JWT, MFA, social login, row-level security | 50K MAU |

| \*\*File Storage\*\* | Supabase Storage | S3-compatible, CDN, signed URLs | 1GB storage |

| \*\*Email\*\* | Resend + React Email | Developer-friendly, 3K emails free | 3K/month |

| \*\*Payments\*\* | Razorpay (external links) | No backend processing, Vercel-safe | Transaction fee only |

| \*\*Analytics\*\* | Plausible (self-hosted) or Vercel Analytics | Privacy-first, lightweight | Self-hosted free |

| \*\*Monitoring\*\* | Sentry (free tier) | Error tracking, performance | 5K events/month |

| \*\*Domain/DNS\*\* | Cloudflare (free) | Fast DNS, free SSL, DDoS protection | Unlimited |

\---

\## 🗄️ DATABASE SCHEMA (Supabase PostgreSQL)

\### Core Tables with Row Level Security (RLS)

\`\`\`sql

\-- ============================================

\-- 1. TENANTS TABLE (Master record per influencer)

\-- ============================================

CREATE TABLE tenants (

id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),

slug TEXT UNIQUE NOT NULL, -- URL identifier

custom\_domain TEXT UNIQUE, -- www.influencer.com

status TEXT DEFAULT 'active', -- active, suspended, trial

plan TEXT DEFAULT 'starter', -- starter, pro, premium

branding JSONB NOT NULL DEFAULT '{}',

settings JSONB NOT NULL DEFAULT '{}',

subscription\_status TEXT DEFAULT 'active',

created\_at TIMESTAMPTZ DEFAULT NOW(),

updated\_at TIMESTAMPTZ DEFAULT NOW()

);

\-- ============================================

\-- 2. PROFILES TABLE (Influencer details)

\-- ============================================

CREATE TABLE profiles (

id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),

tenant\_id UUID REFERENCES tenants(id) ON DELETE CASCADE,

user\_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,

full\_name TEXT NOT NULL,

bio TEXT,

avatar\_url TEXT,

cover\_url TEXT,

social\_links JSONB DEFAULT '{}', -- {instagram, youtube, twitter, etc}

contact\_email TEXT,

contact\_phone TEXT,

location TEXT,

languages TEXT\[\] DEFAULT ARRAY\['en', 'hi'\],

created\_at TIMESTAMPTZ DEFAULT NOW()

);

\-- ============================================

\-- 3. CONTENT BLOCKS (Dynamic page builder)

\-- ============================================

CREATE TABLE content\_blocks (

id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),

tenant\_id UUID REFERENCES tenants(id) ON DELETE CASCADE,

page\_slug TEXT NOT NULL, -- home, about, merch, contact

block\_type TEXT NOT NULL, -- hero, stats, gallery, cta, etc

block\_data JSONB NOT NULL,

sort\_order INTEGER DEFAULT 0,

is\_published BOOLEAN DEFAULT true,

created\_at TIMESTAMPTZ DEFAULT NOW(),

updated\_at TIMESTAMPTZ DEFAULT NOW()

);

\-- ============================================

\-- 4. MEDIA KIT (Live stats + rates)

\-- ============================================

CREATE TABLE media\_kit (

id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),

tenant\_id UUID REFERENCES tenants(id) ON DELETE CASCADE,

platform TEXT NOT NULL, -- instagram, youtube, twitter

followers\_count INTEGER,

engagement\_rate DECIMAL(5,2),

avg\_views INTEGER,

demographics JSONB, -- {age, gender, location}

rates JSONB, -- {reel: X, story: Y, integration: Z}

last\_synced TIMESTAMPTZ,

UNIQUE(tenant\_id, platform)

);

\-- ============================================

\-- 5. PRODUCTS (Merch / Digital goods)

\-- ============================================

CREATE TABLE products (

id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),

tenant\_id UUID REFERENCES tenants(id) ON DELETE CASCADE,

title TEXT NOT NULL,

description TEXT,

price DECIMAL(10,2) NOT NULL,

currency TEXT DEFAULT 'INR',

images TEXT\[\],

external\_link TEXT, -- Razorpay/Instamojo link

product\_type TEXT DEFAULT 'physical', -- physical, digital, service

is\_active BOOLEAN DEFAULT true,

stock INTEGER,

created\_at TIMESTAMPTZ DEFAULT NOW()

);

\-- ============================================

\-- 6. INQUIRIES (Brand lead management)

\-- ============================================

CREATE TABLE inquiries (

id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),

tenant\_id UUID REFERENCES tenants(id) ON DELETE CASCADE,

brand\_name TEXT NOT NULL,

contact\_name TEXT,

email TEXT NOT NULL,

phone TEXT,

budget\_min INTEGER,

budget\_max INTEGER,

campaign\_type TEXT,

message TEXT,

status TEXT DEFAULT 'new', -- new, contacted, negotiating, closed, rejected

notes TEXT,

assigned\_to UUID,

created\_at TIMESTAMPTZ DEFAULT NOW(),

updated\_at TIMESTAMPTZ DEFAULT NOW()

);

\-- ============================================

\-- 7. SUBSCRIBERS (Audience ownership)

\-- ============================================

CREATE TABLE subscribers (

id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),

tenant\_id UUID REFERENCES tenants(id) ON DELETE CASCADE,

email TEXT NOT NULL,

phone TEXT,

name TEXT,

source TEXT DEFAULT 'website', -- website, instagram, event

tags TEXT\[\] DEFAULT '{}',

is\_verified BOOLEAN DEFAULT false,

unsubscribed\_at TIMESTAMPTZ,

created\_at TIMESTAMPTZ DEFAULT NOW(),

UNIQUE(tenant\_id, email)

);

\-- ============================================

\-- 8. BOOKINGS (Calendar integration)

\-- ============================================

CREATE TABLE bookings (

id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),

tenant\_id UUID REFERENCES tenants(id) ON DELETE CASCADE,

meeting\_type TEXT NOT NULL, -- discovery, strategy, collaboration

scheduled\_at TIMESTAMPTZ NOT NULL,

duration\_minutes INTEGER DEFAULT 30,

attendee\_email TEXT NOT NULL,

attendee\_name TEXT,

status TEXT DEFAULT 'confirmed', -- pending, confirmed, cancelled, completed

meeting\_link TEXT,

notes TEXT,

created\_at TIMESTAMPTZ DEFAULT NOW()

);

\-- ============================================

\-- 9. AUDIT LOG (Security & compliance)

\-- ============================================

CREATE TABLE audit\_logs (

id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),

tenant\_id UUID REFERENCES tenants(id) ON DELETE CASCADE,

user\_id UUID,

action TEXT NOT NULL, -- login, content\_update, delete, export

resource\_type TEXT,

resource\_id UUID,

ip\_address TEXT,

user\_agent TEXT,

metadata JSONB,

created\_at TIMESTAMPTZ DEFAULT NOW()

);

\-- ============================================

\-- 10. USAGE ANALYTICS (Per-tenant tracking)

\-- ============================================

CREATE TABLE usage\_metrics (

id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),

tenant\_id UUID REFERENCES tenants(id) ON DELETE CASCADE,

metric\_date DATE NOT NULL,

page\_views INTEGER DEFAULT 0,

unique\_visitors INTEGER DEFAULT 0,

inquiries\_count INTEGER DEFAULT 0,

subscribers\_count INTEGER DEFAULT 0,

api\_calls INTEGER DEFAULT 0,

storage\_used\_mb DECIMAL(10,2) DEFAULT 0,

UNIQUE(tenant\_id, metric\_date)

);

\-- ============================================

\-- ROW LEVEL SECURITY POLICIES (CRITICAL!)

\-- ============================================

\-- Enable RLS on all tables

ALTER TABLE tenants ENABLE ROW LEVEL SECURITY;

ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

ALTER TABLE content\_blocks ENABLE ROW LEVEL SECURITY;

ALTER TABLE media\_kit ENABLE ROW LEVEL SECURITY;

ALTER TABLE products ENABLE ROW LEVEL SECURITY;

ALTER TABLE inquiries ENABLE ROW LEVEL SECURITY;

ALTER TABLE subscribers ENABLE ROW LEVEL SECURITY;

ALTER TABLE bookings ENABLE ROW LEVEL SECURITY;

ALTER TABLE audit\_logs ENABLE ROW LEVEL SECURITY;

ALTER TABLE usage\_metrics ENABLE ROW LEVEL SECURITY;

\-- Policy: Users can only access their own tenant's data

CREATE POLICY "Tenant isolation" ON profiles

FOR ALL USING (

user\_id = auth.uid() OR

tenant\_id IN (

SELECT id FROM tenants

WHERE id IN (

SELECT tenant\_id FROM profiles WHERE user\_id = auth.uid()

)

)

);

\-- Similar policies for all other tables...

\-- (AI will generate complete RLS policies during implementation)

\-- ============================================

\-- INDEXES (Performance optimization)

\-- ============================================

CREATE INDEX idx\_tenants\_slug ON tenants(slug);

CREATE INDEX idx\_tenants\_domain ON tenants(custom\_domain);

CREATE INDEX idx\_content\_tenant\_page ON content\_blocks(tenant\_id, page\_slug);

CREATE INDEX idx\_inquiries\_tenant\_status ON inquiries(tenant\_id, status);

CREATE INDEX idx\_subscribers\_tenant\_email ON subscribers(tenant\_id, email);

CREATE INDEX idx\_usage\_tenant\_date ON usage\_metrics(tenant\_id, metric\_date);

\`\`\`

\---

\## 🔐 SECURITY BLUEPRINT

\### Multi-Layer Security Architecture

\#### Layer 1: Authentication & Authorization

\`\`\`typescript

// Supabase Auth with enhanced security

\- Email/Password with email verification

\- Optional 2FA (TOTP) for admin accounts

\- Session management with refresh tokens

\- Rate limiting on login attempts (5 per minute)

\- Account lockout after 10 failed attempts

\- Password requirements: 8+ chars, 1 number, 1 special char

\`\`\`

\#### Layer 2: Tenant Isolation (RLS)

\`\`\`sql

\-- Every query automatically filtered by tenant

\-- Even if code has bug, database prevents cross-tenant access

CREATE POLICY "Users see only their tenant data" ON content\_blocks

FOR ALL

USING (tenant\_id = get\_user\_tenant\_id(auth.uid()));

\`\`\`

\#### Layer 3: Input Validation & Sanitization

\`\`\`typescript

// Zod schemas for all API inputs

\- XSS prevention (sanitize HTML inputs)

\- SQL injection prevention (parameterized queries only)

\- File upload validation (type, size, content)

\- Rate limiting per endpoint (100 req/min per user)

\`\`\`

\#### Layer 4: Data Protection

\`\`\`typescript

\- All sensitive data encrypted at rest (Supabase default)

\- HTTPS enforced (Vercel auto-SSL)

\- Secure cookies (httpOnly, secure, sameSite)

\- CSP headers configured

\- No sensitive data in localStorage

\`\`\`

\#### Layer 5: Audit & Monitoring

\`\`\`typescript

\- All admin actions logged in audit\_logs table

\- Failed login attempts tracked

\- Suspicious activity alerts (email to admin)

\- Weekly security reports

\- Data export logs (DPDP compliance)

\`\`\`

\#### Layer 6: Backup & Recovery

\`\`\`typescript

\- Supabase automatic daily backups (7-day retention)

\- Point-in-time recovery enabled

\- Weekly manual backups to separate storage

\- Disaster recovery plan documented

\`\`\`

\---

\## 🎨 FEATURE LIST (Comprehensive)

\### A. PUBLIC WEBSITE FEATURES (Visitor-facing)

\#### A1. Dynamic Landing Pages

\- \[ \] Hero section with video/image background

\- \[ \] Animated stats counter (followers, views, etc)

\- \[ \] Social proof carousel (brand logos, testimonials)

\- \[ \] CTA sections (Work with me, Buy merch, Subscribe)

\- \[ \] Mobile-first responsive design

\- \[ \] Dark/Light mode toggle

\- \[ \] Multi-language support (i18n)

\#### A2. Media Kit (Live & Auto-updated)

\- \[ \] Real-time follower counts (API integration)

\- \[ \] Engagement rate calculator

\- \[ \] Audience demographics charts

\- \[ \] Past collaboration showcase

\- \[ \] Rate card (editable by influencer)

\- \[ \] Downloadable PDF generation

\- \[ \] Brand inquiry form with auto-assignment

\#### A3. Portfolio / Work Showcase

\- \[ \] Video gallery (YouTube/Instagram embeds)

\- \[ \] Case studies with metrics

\- \[ \] Filter by category/platform

\- \[ \] Lightbox viewer

\- \[ \] Share buttons

\#### A4. Merch / Product Store

\- \[ \] Product grid with filters

\- \[ \] Product detail pages

\- \[ \] External checkout (Razorpay/Instamojo links)

\- \[ \] Wishlist functionality

\- \[ \] Recently viewed

\- \[ \] Related products

\#### A5. Blog / Insights (Optional)

\- \[ \] Markdown editor in admin

\- \[ \] Categories & tags

\- \[ \] SEO optimization

\- \[ \] Social sharing

\- \[ \] Newsletter signup integration

\#### A6. Booking / Calendar

\- \[ \] Meeting types (discovery, strategy, collab)

\- \[ \] Availability settings

\- \[ \] Timezone detection

\- \[ \] Auto email confirmations

\- \[ \] Google Calendar / Outlook sync

\- \[ \] Payment integration for paid consultations

\#### A7. Subscriber Capture

\- \[ \] Email signup forms (multiple placements)

\- \[ \] Lead magnets (free PDF, exclusive content)

\- \[ \] Double opt-in

\- \[ \] Preference center

\- \[ \] Unsubscribe management

\#### A8. Contact & Inquiry

\- \[ \] Multi-step inquiry form

\- \[ \] Budget range selector

\- \[ \] Campaign type dropdown

\- \[ \] File upload (brief documents)

\- \[ \] Auto-responder email

\- \[ \] Spam protection (hCaptcha/Turnstile)

\---

\### B. ADMIN PANEL FEATURES (Influencer-facing)

\#### B1. Dashboard

\- \[ \] Overview cards (views, inquiries, subscribers, revenue)

\- \[ \] Recent activity feed

\- \[ \] Quick actions

\- \[ \] Performance charts (7d, 30d, 90d)

\- \[ \] Todo list / reminders

\#### B2. Content Manager (Visual Page Builder)

\- \[ \] Drag-and-drop block editor

\- \[ \] Pre-built block templates

\- \[ \] Live preview

\- \[ \] Version history (rollback)

\- \[ \] Scheduled publishing

\- \[ \] A/B testing (premium feature)

\#### B3. Branding Customization

\- \[ \] Logo upload

\- \[ \] Color palette picker

\- \[ \] Font selection (Google Fonts)

\- \[ \] Layout templates (5-10 options)

\- \[ \] Custom CSS (premium)

\- \[ \] Favicon & OG image

\#### B4. Media Kit Manager

\- \[ \] Platform connections (Instagram, YouTube, Twitter API)

\- \[ \] Manual stats override

\- \[ \] Rate card editor

\- \[ \] Past collaborations log

\- \[ \] Auto-sync schedule

\#### B5. Product / Merch Manager

\- \[ \] Add/edit/delete products

\- \[ \] Bulk upload

\- \[ \] Inventory tracking

\- \[ \] External link management

\- \[ \] Sales analytics

\#### B6. Inquiry CRM

\- \[ \] Kanban board (New → Contacted → Negotiating → Closed)

\- \[ \] Email templates (quick replies)

\- \[ \] Internal notes

\- \[ \] Assignment to team members

\- \[ \] Follow-up reminders

\- \[ \] Export to CSV

\#### B7. Subscriber Management

\- \[ \] Subscriber list with filters

\- \[ \] Tags & segments

\- \[ \] Bulk actions

\- \[ \] Import/Export (CSV)

\- \[ \] Newsletter composer

\- \[ \] Send history & analytics

\#### B8. Booking Manager

\- \[ \] Calendar view

\- \[ \] Availability settings

\- \[ \] Meeting types & durations

\- \[ \] Buffer times

\- \[ \] Payment requirements

\- \[ \] Cancellation policies

\#### B9. Analytics

\- \[ \] Traffic sources

\- \[ \] Page performance

\- \[ \] Conversion tracking

\- \[ \] Geographic data

\- \[ \] Device breakdown

\- \[ \] Custom date ranges

\#### B10. Settings

\- \[ \] Profile information

\- \[ \] Custom domain setup

\- \[ \] Social media links

\- \[ \] Notification preferences

\- \[ \] Team members (premium)

\- \[ \] API keys (integrations)

\- \[ \] Data export (full backup)

\- \[ \] Account deletion (GDPR/DPDP)

\---

\### C. AUTOMATION & INTEGRATIONS

\#### C1. Platform Integrations

\- \[ \] Instagram Graph API (stats sync)

\- \[ \] YouTube Data API (stats sync)

\- \[ \] Twitter API v2 (stats sync)

\- \[ \] Google Analytics 4 (tracking)

\- \[ \] Google Search Console (SEO)

\- \[ \] Razorpay (payments)

\- \[ \] Instamojo (payments)

\- \[ \] Mailchimp / ConvertKit (email)

\- \[ \] Zapier (custom workflows)

\- \[ \] Make.com (automation)

\#### C2. Email Automation

\- \[ \] Welcome series for new subscribers

\- \[ \] Inquiry acknowledgment

\- \[ \] Booking confirmations

\- \[ \] Weekly analytics digest

\- \[ \] Abandoned cart (for merch)

\- \[ \] Re-engagement campaigns

\#### C3. Notification System

\- \[ \] In-app notifications

\- \[ \] Email notifications

\- \[ \] SMS (premium, via Twilio)

\- \[ \] Webhook support

\- \[ \] Slack/Discord integration

\---

\### D. AGENCY FEATURES (Safa Website Solutions)

\#### D1. Super Admin Dashboard

\- \[ \] All tenants overview

\- \[ \] Revenue tracking

\- \[ \] Usage monitoring

\- \[ \] Support tickets

\- \[ \] Feature flags

\- \[ \] System health

\#### D2. Client Management

\- \[ \] Bulk tenant creation

\- \[ \] Plan upgrades/downgrades

\- \[ \] Suspensions

\- \[ \] Custom onboarding flows

\- \[ \] White-label settings

\#### D3. Template Management

\- \[ \] Template library

\- \[ \] Template preview

\- \[ \] Clone templates

\- \[ \] Version control

\- \[ \] Template marketplace (future)

\#### D4. Billing & Invoicing

\- \[ \] Razorpay subscription integration

\- \[ \] Auto-invoicing

\- \[ \] Payment reminders

\- \[ \] Revenue reports

\- \[ \] Tax compliance (GST)

\---

\## 🎯 MULTI-TENANT STRATEGY

\### Tenant Resolution Flow

\`\`\`typescript

// middleware.ts (Next.js)

import { NextResponse } from 'next/server'

import type { NextRequest } from 'next/server'

import { createClient } from '@supabase/supabase-js'

export async function middleware(request: NextRequest) {

const hostname = request.headers.get('host')

const supabase = createClient(

process.env.NEXT\_PUBLIC\_SUPABASE\_URL!,

process.env.NEXT\_PUBLIC\_SUPABASE\_ANON\_KEY!

)

// 1. Check if custom domain

let tenant = null

const { data } = await supabase

.from('tenants')

.select('\*')

.eq('custom\_domain', hostname)

.single()

tenant = data

// 2. If not custom domain, check subdomain

if (!tenant && hostname?.includes('.safawebsites.com')) {

const subdomain = hostname.split('.')\[0\]

const { data: subData } = await supabase

.from('tenants')

.select('\*')

.eq('slug', subdomain)

.single()

tenant = subData

}

// 3. If no tenant found, redirect to main site

if (!tenant) {

return NextResponse.next()

}

// 4. Rewrite to tenant-specific route

const url = request.nextUrl.clone()

url.pathname = \`/tenant/${tenant.slug}${url.pathname}\`

// 5. Set tenant context in headers

const response = NextResponse.rewrite(url)

response.headers.set('x-tenant-id', tenant.id)

response.headers.set('x-tenant-slug', tenant.slug)

return response

}

export const config = {

matcher: \['/((?!api|\_next/static|\_next/image|favicon.ico).\*)'\],

}

\`\`\`

\### Data Isolation Strategy

\`\`\`typescript

// lib/tenant.ts

export async function getTenantData(request: NextRequest) {

const tenantId = request.headers.get('x-tenant-id')

if (!tenantId) throw new Error('Tenant not found')

const supabase = createServerClient()

// All queries automatically filtered by RLS

const { data: tenant } = await supabase

.from('tenants')

.select(\`

\*,

profiles(\*),

content\_blocks(\*),

media\_kit(\*),

products(\*)

\`)

.eq('id', tenantId)

.single()

return tenant

}

\`\`\`

\---

\## 🚀 DEPLOYMENT & SCALING

\### Vercel Configuration

\`\`\`json

// vercel.json

{

"framework": "nextjs",

"regions": \["bom1"\], // Mumbai for Indian audience

"functions": {

"pages/api/\*\*/\*.ts": {

"memory": 1024,

"maxDuration": 10

}

},

"headers": \[

{

"source": "/(.\*)",

"headers": \[

{ "key": "X-Content-Type-Options", "value": "nosniff" },

{ "key": "X-Frame-Options", "value": "DENY" },

{ "key": "X-XSS-Protection", "value": "1; mode=block" },

{ "key": "Referrer-Policy", "value": "strict-origin-when-cross-origin" }

\]

}

\],

"redirects": \[

{ "source": "/home", "destination": "/", "permanent": true }

\]

}

\`\`\`

\### Supabase Configuration

\`\`\`yaml

\# supabase/config.toml

\[api\]

enabled = true

port = 54321

schemas = \["public", "storage"\]

\[db\]

port = 54322

\[studio\]

enabled = true

port = 54323

\[auth\]

enabled = true

site\_url = "https://safawebsites.com"

additional\_redirect\_urls = \["https://\*.safawebsites.com/\*\*"\]

jwt\_expiry = 3600

enable\_refresh\_token\_rotation = true

refresh\_token\_reuse\_interval = 10

\[storage\]

enabled = true

file\_size\_limit = "50MiB"

\`\`\`

\### Scaling Strategy

| Stage | Clients | Solution | Cost |

|-------|---------|----------|------|

| \*\*Phase 1\*\* | 0-30 | Vercel Hobby + Supabase Free | ₹0 |

| \*\*Phase 2\*\* | 30-100 | Vercel Pro + Supabase Pro | ₹3,700/mo |

| \*\*Phase 3\*\* | 100-500 | Vercel Pro + Supabase Pro + CDN | ₹8,000/mo |

| \*\*Phase 4\*\* | 500-2000 | Vercel Enterprise + Supabase Team | ₹25,000/mo |

| \*\*Phase 5\*\* | 2000+ | Self-hosted or Cloudflare migration | Custom |

\### Performance Optimization

\`\`\`typescript

// 1. Image optimization

import Image from 'next/image'

src={tenant.branding.logo}

width={200}

height={60}

priority

placeholder="blur"

/>

// 2. Data caching

import { unstable\_cache } from 'next/cache'

const getTenantData = unstable\_cache(

async (slug: string) => {

// fetch from Supabase

},

\['tenant-data'\],

{ revalidate: 3600 } // 1 hour

)

// 3. Edge runtime for API routes

export const runtime = 'edge'

export const dynamic = 'force-dynamic'

// 4. Prefetching

About

// 5. Lazy loading

const HeavyComponent = dynamic(() => import('./HeavyComponent'), {

loading: () =>

Loading...

})

\`\`\`

\---

\## 💰 COST ANALYSIS (Free Tier Math)

\### Supabase Free Tier Breakdown

| Resource | Limit | Usage Per Client | Max Clients |

|----------|-------|------------------|-------------|

| Database | 500 MB | ~2-5 MB | 100-250 |

| Storage | 1 GB | ~10-20 MB | 50-100 |

| Bandwidth | 2 GB/mo | ~50 MB/mo | 40 |

| Edge Functions | 500K invocations | ~1K/mo | 500 |

| Auth MAU | 50,000 | ~50 | 1000 |

| Realtime | 200 concurrent | ~2 | 100 |

\*\*Bottleneck:\*\* Storage & Bandwidth (50-100 clients on free tier)

\### Cost Optimization Strategies

\#### Strategy 1: Aggressive Caching

\`\`\`typescript

// Cache everything possible

\- Static pages: ISR (revalidate: 3600)

\- API responses: Edge caching

\- Images: CDN with long cache headers

\- Database queries: Application-level cache

\`\`\`

\#### Strategy 2: Image Optimization

\`\`\`typescript

// Before upload, compress images

\- Use Sharp.js for server-side optimization

\- Convert to WebP/AVIF

\- Generate multiple sizes

\- Lazy load below fold

\- Estimated savings: 70-80% bandwidth

\`\`\`

\#### Strategy 3: Smart Data Fetching

\`\`\`typescript

// Only fetch what's needed

\- Use GraphQL-style selective queries

\- Pagination for large lists

\- Infinite scroll instead of loading all

\- Estimated savings: 50% bandwidth

\`\`\`

\#### Strategy 4: Client-Side Storage

\`\`\`typescript

// Cache in browser

\- LocalStorage for user preferences

\- IndexedDB for offline content

\- Service workers for static assets

\- Estimated savings: 30% API calls

\`\`\`

\### Realistic Free Tier Capacity

With optimizations:

\- \*\*Conservative:\*\* 50 clients

\- \*\*Optimistic:\*\* 100 clients

\- \*\*Aggressive:\*\* 150 clients

\*\*Recommendation:\*\* Plan to upgrade to Pro at 50 clients (by then revenue will cover ₹3,700/mo easily)

\---

\## ⚖️ COMPLIANCE & LEGAL

\### DPDP Act 2023 (India's Data Protection Law)

\#### Requirements Checklist

\- \[ \] \*\*Consent Management:\*\* Clear opt-in for data collection

\- \[ \] \*\*Data Minimization:\*\* Only collect necessary data

\- \[ \] \*\*Purpose Limitation:\*\* Use data only for stated purpose

\- \[ \] \*\*Storage Limitation:\*\* Delete data when no longer needed

\- \[ \] \*\*Accuracy:\*\* Allow users to correct their data

\- \[ \] \*\*Transparency:\*\* Privacy policy in simple language

\- \[ \] \*\*Data Principal Rights:\*\*

\- Right to access their data

\- Right to correction

\- Right to erasure (right to be forgotten)

\- Right to grievance redressal

\- \[ \] \*\*Data Fiduciary Obligations:\*\*

\- Implement security safeguards

\- Report data breaches within 72 hours

\- Appoint Data Protection Officer (if processing large volumes)

\#### Implementation

\`\`\`typescript

// 1. Consent Banner

onAccept={() => saveConsent('accepted')}

onReject={() => saveConsent('rejected')}

/>

// 2. Data Export (Right to Access)

app/api/user/export-data/route.ts

export async function GET() {

const user = await getUser()

const data = await collectAllUserData(user.id)

return Response.json(data)

}

// 3. Data Deletion (Right to Erasure)

app/api/user/delete-account/route.ts

export async function DELETE() {

const user = await getUser()

await deleteAllUserData(user.id)

await deleteUser(user.id)

return Response.json({ success: true })

}

// 4. Privacy Policy Template

// Dynamic privacy policy per tenant with their details

\`\`\`

\### Vercel Terms Compliance

\#### What's Allowed (Free Tier)

✅ Hosting client websites (service model)

✅ Charging setup/maintenance fees

✅ Using custom domains

✅ Commercial use (selling services)

✅ Multiple projects (within limits)

\#### What's NOT Allowed

❌ Reselling hosting as a product

❌ Using Vercel as a CDN for non-web assets

❌ Exceeding bandwidth limits intentionally

❌ Using for illegal content

❌ Running crypto mining

\#### Safe Business Model

\`\`\`

✅ Charge: "Website Design & Development Fee" (one-time)

✅ Charge: "Monthly Maintenance & Support" (recurring)

✅ Say: "Hosting is included complimentary"

❌ Don't say: "Hosting fee" or "Server rental"

\`\`\`

\### Terms of Service (For Influencers)

\`\`\`markdown

\# Terms of Service - Safa Website Solutions

\## 1. Service Description

Safa Website Solutions provides website design, development, and maintenance services for content creators and influencers.

\## 2. Ownership

\- You retain 100% ownership of your content, domain, and subscriber data

\- Safa Website Solutions provides technical infrastructure and maintenance

\- You can export all your data at any time

\- You can migrate to another provider with our assistance

\## 3. Data Protection

\- We comply with DPDP Act 2023 and GDPR

\- Your data is encrypted and backed up daily

\- We never sell or share your data

\- You can request data deletion anytime

\## 4. Hosting

\- Website hosting is provided as part of our service package

\- We use industry-standard infrastructure (Vercel, Supabase)

\- 99.9% uptime SLA

\- Automatic SSL certificates

\## 5. Acceptable Use

\- No illegal content

\- No hate speech or harassment

\- No copyright infringement

\- No spam or malicious activity

\## 6. Termination

\- You can cancel anytime with 30 days notice

\- We'll help you migrate your data

\- Pro-rated refund for unused period

\`\`\`

\---

\## 📅 PHASE-WISE ROADMAP

\### Phase 1: MVP (Weeks 1-4)

\*\*Goal:\*\* Launch with core features, get first 10 clients

\#### Week 1: Foundation

\- \[ \] Setup Vercel + Supabase accounts

\- \[ \] Initialize Next.js project with TypeScript

\- \[ \] Configure Tailwind + shadcn/ui

\- \[ \] Create database schema (run migrations)

\- \[ \] Setup RLS policies

\- \[ \] Basic authentication flow

\#### Week 2: Core Features

\- \[ \] Tenant resolution middleware

\- \[ \] Public site renderer (home, about, contact)

\- \[ \] Admin panel layout

\- \[ \] Content block editor (basic)

\- \[ \] Branding customization (colors, logo)

\#### Week 3: Business Features

\- \[ \] Media Kit page with live stats

\- \[ \] Brand inquiry form + CRM

\- \[ \] Product/Merch listing

\- \[ \] Subscriber capture

\- \[ \] Email notifications (Resend)

\#### Week 4: Polish & Launch

\- \[ \] Custom domain setup

\- \[ \] SEO optimization

\- \[ \] Performance testing

\- \[ \] Security audit

\- \[ \] Documentation

\- \[ \] Landing page for Safa Website Solutions

\- \[ \] First client onboarding

\*\*Deliverable:\*\* Working platform with 1 template, basic admin, inquiry system

\---

\### Phase 2: Enhancement (Weeks 5-8)

\*\*Goal:\*\* Add premium features, scale to 30 clients

\#### Week 5: Advanced Features

\- \[ \] Visual page builder (drag-drop)

\- \[ \] Multiple templates (3-5 options)

\- \[ \] Blog/Insights section

\- \[ \] Booking/calendar integration

\- \[ \] Advanced analytics dashboard

\#### Week 6: Integrations

\- \[ \] Instagram/YouTube API sync

\- \[ \] Razorpay/Instamojo integration

\- \[ \] Google Analytics

\- \[ \] Email marketing (Mailchimp)

\- \[ \] Social media auto-posting

\#### Week 7: Automation

\- \[ \] Automated onboarding flow

\- \[ \] Email sequences (welcome, tips)

\- \[ \] Usage tracking & alerts

\- \[ \] Auto-scaling rules

\- \[ \] Backup automation

\#### Week 8: Agency Tools

\- \[ \] Super admin dashboard

\- \[ \] Client management

\- \[ \] Billing integration

\- \[ \] Support ticket system

\- \[ \] Template marketplace

\*\*Deliverable:\*\* Full-featured platform with 5 templates, integrations, agency tools

\---

\### Phase 3: Scale (Weeks 9-12)

\*\*Goal:\*\* Optimize for 100+ clients, prepare for growth

\#### Week 9: Performance

\- \[ \] Advanced caching strategies

\- \[ \] Image optimization pipeline

\- \[ \] CDN configuration

\- \[ \] Database query optimization

\- \[ \] Load testing

\#### Week 10: Security Hardening

\- \[ \] Penetration testing

\- \[ \] Security audit

\- \[ \] Compliance check (DPDP, GDPR)

\- \[ \] Incident response plan

\- \[ \] Backup verification

\#### Week 11: Advanced Features

\- \[ \] A/B testing

\- \[ \] Multi-language support

\- \[ \] Team collaboration

\- \[ \] API access (for developers)

\- \[ \] White-label options

\#### Week 12: Growth Prep

\- \[ \] Referral system

\- \[ \] Affiliate program

\- \[ \] Partner integrations

\- \[ \] Marketing automation

\- \[ \] Customer success workflows

\*\*Deliverable:\*\* Enterprise-ready platform, 100+ client capacity

\---

\### Phase 4: Monetization (Months 4-6)

\*\*Goal:\*\* Maximize revenue, build moat

\- \[ \] Premium features (pay-per-use)

\- \[ \] Template marketplace (creator economy)

\- \[ \] Integration marketplace

\- \[ \] Consulting services

\- \[ \] Training/certification program

\- \[ \] Strategic partnerships (MCNs, brands)

\---

\## 🤖 AI PROMPTS FOR BUILDING

\### Prompt 1: Project Initialization

\`\`\`

I'm building a multi-tenant influencer website platform called "Safa Website Solutions" using Next.js 14 + Supabase + Vercel.

TASK: Initialize the project with best practices.

Requirements:

1\. Next.js 14 with App Router and TypeScript

2\. Tailwind CSS + shadcn/ui components

3\. Supabase client setup with environment variables

4\. Folder structure for multi-tenant architecture

5\. ESLint + Prettier configuration

6\. Husky for git hooks

7\. Basic middleware for tenant resolution

8\. Error boundary components

9\. Loading states and skeleton screens

10\. SEO metadata configuration

Provide:

\- Complete package.json with all dependencies

\- tsconfig.json optimized for Next.js

\- tailwind.config.ts with custom theme

\- Folder structure diagram

\- Initial middleware.ts code

\- .env.example file

\- README.md with setup instructions

Make it production-ready and scalable for 1000+ tenants.

\`\`\`

\### Prompt 2: Database Schema

\`\`\`

Based on the blueprint in INFLUENCER\_OS\_BLUEPRINT.md, create the complete Supabase database setup.

TASK: Generate all SQL migrations and RLS policies.

Requirements:

1\. All 10 tables with proper relationships

2\. Complete RLS policies for tenant isolation

3\. Indexes for performance

4\. Triggers for updated\_at timestamps

5\. Functions for common operations (get\_user\_tenant\_id, etc)

6\. Seed data for testing (1 sample tenant)

7\. Migration files in correct order

8\. Rollback scripts

Provide:

\- supabase/migrations/ folder with all SQL files

\- Clear instructions to run migrations

\- Verification queries to test RLS

\- Sample data insertion script

Ensure security: No tenant can access another tenant's data even if they guess IDs.

\`\`\`

\### Prompt 3: Multi-Tenant Middleware

\`\`\`

Create the Next.js middleware for multi-tenant routing.

TASK: Implement tenant resolution with custom domains and subdomains.

Requirements:

1\. Check custom domain first (exact match)

2\. Fall back to subdomain (\*.safawebsites.com)

3\. Rewrite URLs to /tenant/\[slug\]/\*

4\. Set tenant context in headers

5\. Handle edge cases (www prefix, trailing slashes)

6\. Cache tenant data for performance

7\. Handle not-found tenants gracefully

8\. Support for preview mode

9\. Rate limiting per tenant

10\. Logging for debugging

Provide:

\- Complete middleware.ts code

\- Helper functions (getTenantByDomain, etc)

\- Error handling

\- Test cases

\- Performance optimization tips

Make it edge-compatible and fast (<10ms overhead).

\`\`\`

\### Prompt 4: Admin Panel

\`\`\`

Build the admin panel for influencers to manage their websites.

TASK: Create a complete admin dashboard with all features.

Requirements:

1\. Authentication (login, logout, password reset)

2\. Dashboard with overview cards and charts

3\. Content manager (visual page builder)

4\. Media kit editor (stats, rates, collaborations)

5\. Product manager (merch store)

6\. Inquiry CRM (kanban board)

7\. Subscriber management

8\. Booking/calendar settings

9\. Analytics dashboard

10\. Settings (profile, domain, team, billing)

Tech Stack:

\- React components with shadcn/ui

\- React Hook Form + Zod validation

\- TanStack Query for data fetching

\- Recharts for analytics

\- React DnD for drag-drop

\- Date-fns for date handling

Provide:

\- Complete component structure

\- API integration code

\- Form validation schemas

\- State management approach

\- Responsive design

\- Accessibility (WCAG 2.1 AA)

Make it intuitive, fast, and mobile-friendly.

\`\`\`

\### Prompt 5: Public Site Renderer

\`\`\`

Create the public-facing website renderer for influencers.

TASK: Build dynamic pages that load tenant-specific content.

Requirements:

1\. Dynamic routing (/tenant/\[slug\]/\*)

2\. Fetch tenant data based on middleware context

3\. Render content blocks dynamically

4\. Apply tenant branding (colors, fonts, logo)

5\. Responsive design (mobile-first)

6\. SEO optimization (meta tags, structured data)

7\. Performance (ISR, caching, lazy loading)

8\. Accessibility (semantic HTML, ARIA)

9\. Analytics integration

10\. Social sharing (Open Graph, Twitter Cards)

Pages to build:

\- Home (hero, stats, CTA)

\- About (bio, story)

\- Media Kit (live stats, rates, inquiry form)

\- Portfolio (video gallery)

\- Merch (product listing)

\- Blog (articles)

\- Contact (form)

\- Booking (calendar)

Provide:

\- Page components with TypeScript

\- Content block renderers

\- Styling approach (CSS variables for theming)

\- SEO implementation

\- Performance optimizations

\- Error handling

Make it premium, fast, and customizable per tenant.

\`\`\`

\---

\## ⚠️ GOTCHAS & SOLUTIONS

\### Gotcha 1: Vercel Hobby Plan Limits

\*\*Problem:\*\* 100GB bandwidth, 100GB-hours functions

\*\*Solution:\*\*

\- Aggressive caching (ISR, edge caching)

\- Image optimization (WebP, lazy loading)

\- Monitor usage weekly

\- Upgrade to Pro at 50 clients (₹1,650/mo)

\### Gotcha 2: Supabase Free Tier Storage

\*\*Problem:\*\* Only 1GB storage, fills up fast with images

\*\*Solution:\*\*

\- Compress images before upload (Sharp.js)

\- Use external image CDN (Cloudinary free tier)

\- Store only thumbnails in Supabase

\- Upgrade to Pro at 50 clients (₹2,000/mo)

\### Gotcha 3: Tenant Isolation Bugs

\*\*Problem:\*\* Developer accidentally queries without tenant filter

\*\*Solution:\*\*

\- Strict RLS policies (database-level security)

\- TypeScript types enforce tenant\_id

\- Code review checklist

\- Automated tests for tenant isolation

\- Audit logs for all data access

\### Gotcha 4: Custom Domain SSL

\*\*Problem:\*\* SSL certificate provisioning takes time

\*\*Solution:\*\*

\- Use Vercel's automatic SSL (free)

\- Pre-verify domains before going live

\- Provide clear DNS instructions to clients

\- Fallback to subdomain until SSL ready

\### Gotcha 5: Email Deliverability

\*\*Problem:\*\* Resend free tier has limits, emails go to spam

\*\*Solution:\*\*

\- Verify domain (SPF, DKIM, DMARC)

\- Use professional email templates

\- Warm up email sending gradually

\- Upgrade to paid plan at 1000 emails/day

\### Gotcha 6: API Rate Limits

\*\*Problem:\*\* Instagram/YouTube APIs have strict limits

\*\*Solution:\*\*

\- Cache stats for 1 hour minimum

\- Batch API calls

\- Use webhooks where available

\- Fallback to manual entry if API fails

\### Gotcha 7: Performance Degradation

\*\*Problem:\*\* Site gets slow with more tenants

\*\*Solution:\*\*

\- Database query optimization (indexes)

\- CDN for static assets

\- Edge functions for dynamic content

\- Regular performance audits

\- Load testing before scaling

\### Gotcha 8: Client Data Export

\*\*Problem:\*\* Client wants all their data, complex to extract

\*\*Solution:\*\*

\- Build export feature from day 1

\- Include all tables (content, subscribers, inquiries)

\- Provide multiple formats (JSON, CSV, PDF)

\- Automate with one-click export

\- Document the process clearly

\### Gotcha 9: Backup & Recovery

\*\*Problem:\*\* Accidental data deletion, need to restore

\*\*Solution:\*\*

\- Supabase automatic backups (7-day retention)

\- Enable point-in-time recovery

\- Weekly manual backups to separate storage

\- Test restore process monthly

\- Document disaster recovery plan

\### Gotcha 10: Scope Creep

\*\*Problem:\*\* Clients keep asking for "just one more feature"

\*\*Solution:\*\*

\- Clear feature list in contract

\- Separate "custom development" pricing

\- Use feature flags for beta features

\- Regular client feedback sessions

\- Roadmap transparency

\---

\## 📊 SUCCESS METRICS

\### Business Metrics

\- \*\*Monthly Recurring Revenue (MRR):\*\* Target ₹2L by month 6

\- \*\*Client Acquisition Cost (CAC):\*\* Target <₹5,000

\- \*\*Client Lifetime Value (LTV):\*\* Target >₹50,000

\- \*\*Churn Rate:\*\* Target <5% monthly

\- \*\*Net Promoter Score (NPS):\*\* Target >50

\### Technical Metrics

\- \*\*Uptime:\*\* 99.9% (max 43min downtime/month)

\- \*\*Page Load Time:\*\* <2s (95th percentile)

\- \*\*API Response Time:\*\* <200ms (95th percentile)

\- \*\*Error Rate:\*\* <0.1%

\- \*\*Security Incidents:\*\* 0

\### Client Success Metrics

\- \*\*Average Inquiries/Month:\*\* >20 per client

\- \*\*Subscriber Growth:\*\* >10% monthly

\- \*\*Merch Sales:\*\* >₹10,000/month per client

\- \*\*Brand Deal Conversion:\*\* >30% of inquiries

\---

\## 🎓 LEARNING RESOURCES

\### Must-Watch Tutorials

1\. Next.js 14 Full Course (YouTube)

2\. Supabase Crash Course (YouTube)

3\. Multi-Tenant SaaS Architecture (YouTube)

4\. Vercel Deployment Guide (Official Docs)

\### Must-Read Documentation

1\. Next.js App Router Docs

2\. Supabase RLS Guide

3\. Vercel Edge Network

4\. DPDP Act 2023 Summary

\### Must-Follow Accounts

1\. @vercel (Twitter)

2\. @supabase (Twitter)

3\. @nextjs (Twitter)

4\. Indian Creator Economy newsletters

\---

\## 🏁 CONCLUSION

Yeh blueprint tujhe \*\*zero se hero\*\* tak le jayega. Ek codebase, hazaron clients, premium feel, aur sustainable business.

\*\*Key Takeaways:\*\*

1\. \*\*Start Simple:\*\* MVP pe focus kar, perfection baad mein

2\. \*\*Security First:\*\* RLS policies non-negotiable hain

3\. \*\*Client Ownership:\*\* Domain + data unka, tech tera

4\. \*\*Free Tier Smart:\*\* Optimize before scaling

5\. \*\*Vibe Coding:\*\* AI se kaam le, khod mat phas

\*\*Next Steps:\*\*

1\. Is blueprint ko save kar

2\. Cursor/Lovable khol

3\. Prompt 1 se start kar

4\. Week 1 complete kar

5\. First client close kar

\*\*Remember:\*\* Perfect nahi, \*\*done\*\* better hai. Launch kar, feedback le, iterate kar.

\---

\*Generated for: Safa Website Solutions\*

\*Blueprint Version: 1.0\*

\*Date: June 2026\*

\*Status: Ready for Implementation\*
