# TestimonialPro - Product Specification

**Created:** March 26, 2026 2:19 AM UTC

---

## Product Overview

**Name:** TestimonialPro (or QuickTestimonial, TestimonialLink, EasyProof)

**Tagline:** "Get testimonials from clients in one click. No awkward asking."

**Pain Point:** Asking clients for testimonials is awkward. Most freelancers/agencies never do it. Those who do get ignored or forgotten. Result: no social proof, lower conversions.

**Solution:** One-click testimonial request system. Send a link. Client clicks. Simple form. Auto-formatted testimonial card. Done in 60 seconds.

---

## Target Customer

**Primary:**
- Freelancers (designers, developers, writers)
- Agencies (marketing, design, dev)
- Coaches & consultants
- SaaS founders (early-stage, need social proof)

**Secondary:**
- Course creators
- Service businesses
- Anyone who needs testimonials

**Job to be done:**
"I need testimonials from happy clients but asking is awkward and they never respond to emails."

---

## Core Features (MVP)

### 1. Testimonial Link Generator
**Create Link:**
- Enter client name
- Enter client email (optional, for reminder)
- Customize message (or use default)
- Generate unique link: `testimonial.pro/t/abc123`

**Default Message Template:**
```
Hi [Name],

Could you share quick feedback about working together?

It takes 60 seconds: [link]

Thanks!
[Your Name]
```

### 2. Client Testimonial Form (Public Page)
**Client sees:**
- Your name/logo (if set)
- Simple form:
  - Rating (1-5 stars)
  - Testimonial text (200 char min, 500 max)
  - Their name
  - Their role/company (optional)
  - Photo upload (optional)
- Submit button

**Thank You Page:**
- "Thanks for your feedback!"
- Social share (optional): "I just left a testimonial for [Name]"

### 3. Testimonial Dashboard
**Your dashboard shows:**
- All testimonials (pending, approved, archived)
- Status: Waiting → Submitted → Approved → Published
- Quick approve/reject buttons
- Edit before publishing
- Export options

### 4. Testimonial Cards (Auto-Generated)
**Format:**
```
┌─────────────────────────────────┐
│  ⭐⭐⭐⭐⭐                       │
│                                 │
│  "Working with [You] was        │
│   amazing. Highly recommend!"   │
│                                 │
│  — Sarah Chen                   │
│     Designer at Acme Inc        │
│     [Photo]                     │
└─────────────────────────────────┘
```

**Styles:**
- Clean card (white background)
- Dark card (black background)
- Minimal (text only)
- Gradient (colorful)

### 5. Website Widget
**Embed Code:**
```html
<script src="testimonial.pro/widget.js?id=abc123"></script>
```

**Widget Options:**
- Carousel (scroll through testimonials)
- Grid (3-column layout)
- Single (one testimonial, rotates)
- Ticker (scrolling banner)

**Customization:**
- Colors (match your brand)
- Font
- Border radius
- Shadow
- Animation speed

### 6. Export Options
**Formats:**
- Image (PNG, 1200x630 for social media)
- Text (copy/paste)
- HTML (embed code)
- CSV (all testimonials)
- JSON (API export)

---

## User Flow

### Setup (One-Time):
1. Sign up with email
2. Add your info:
   - Name
   - Logo (optional)
   - Website
   - Default message template
3. Done

### Request Testimonial:
1. Click "Request Testimonial"
2. Enter client name + email
3. Customize message (or use default)
4. Click "Generate Link"
5. Copy link → Send to client (email, Slack, text)

### Client Experience:
1. Click link
2. See simple form:
   - Rate 1-5 stars
   - Write testimonial (2-3 sentences)
   - Add name, role, photo
3. Submit
4. "Thanks!" page

### Review & Publish:
1. Get notification: "New testimonial from Sarah!"
2. Review in dashboard
3. Edit if needed (fix typos, shorten)
4. Approve → Published
5. Export as image or embed widget

---

## Design & Aesthetic

**Style:** Clean, trustworthy, professional

**Inspiration:**
- Testimonial.to (competitor, but clunky)
- Typeform (simple forms)
- Stripe (clean UI)

**Colors:**
- Primary: Deep Blue (#1e40af)
- Secondary: Green (#10b981) - TRUST, SUCCESS
- Background: Light Gray (#f9fafb)
- Text: Dark Gray (#111827)

**Typography:**
- Headings: Inter Bold (clean, modern)
- Body: Inter Regular (readable)
- Testimonials: Georgia or Lora (serif = credibility)

**Key Elements:**
- **Star ratings** - Visual, quick to scan
- **Client photos** - Adds credibility (vs anonymous text)
- **Company logos** - If client is from known brand
- **Quote marks** - Classic testimonial indicator

---

## Pricing

### Free Tier:
- 5 testimonials max
- Basic testimonial cards
- Export as text
- "Powered by TestimonialPro" watermark

### Pro Tier ($29 one-time):
- Unlimited testimonials
- All card styles
- Remove watermark
- Export as image
- Website widget
- Custom branding

### Agency Tier ($9/month):
- Everything in Pro
- Multiple brands (clients)
- Team access
- API access
- White-label (your domain)

---

## Tech Stack

**Frontend:**
- HTML/CSS/JS (MVP)
- Tailwind CSS (styling)
- Public form (no auth required)

**Backend:**
- Supabase (PostgreSQL + Auth)
- Store: users, testimonials, settings
- Storage: client photos

**Widget:**
- Vanilla JS (no dependencies)
- Embeddable script
- Responsive

**Deployment:**
- here.now (landing page)
- Vercel (app + API)

---

## Database Schema

```sql
-- Users
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email TEXT UNIQUE,
  name TEXT,
  logo_url TEXT,
  website TEXT,
  default_message TEXT,
  plan TEXT DEFAULT 'free',
  created_at TIMESTAMP
);

-- Testimonials
CREATE TABLE testimonials (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  link_code TEXT UNIQUE,
  client_name TEXT,
  client_email TEXT,
  client_role TEXT,
  client_company TEXT,
  client_photo_url TEXT,
  rating INTEGER,
  testimonial_text TEXT,
  status TEXT DEFAULT 'pending',
  created_at TIMESTAMP,
  submitted_at TIMESTAMP,
  approved_at TIMESTAMP
);
```

---

## MVP Scope (3-4 hours)

### Must-Have:
- ✅ Landing page (hero, features, pricing, CTA)
- ✅ Testimonial link generator (simple form)
- ✅ Public testimonial form (client fills out)
- ✅ Testimonial card preview (auto-generated)
- ✅ Dashboard (list of testimonials)
- ✅ Export as image (HTML to canvas)

### Phase 2 (After Validation):
- [ ] User accounts (Supabase)
- [ ] Email reminders (auto-send after 3 days)
- [ ] Website widget (embed code)
- [ ] Multiple card styles
- [ ] Custom branding
- [ ] Stripe payments

---

## Competitive Landscape

**Direct Competitors:**
- Testimonial.to ($15/month, clunky UI)
- Senja ($19/month, focused on video)
- Boast ($49/month, enterprise focus)

**Indirect Competitors:**
- Google Forms (manual, no formatting)
- Typeform (general forms, no testimonial focus)
- Email (high friction, low response rate)

**Differentiation:**
- ✅ One-time payment ($29 vs $15-49/month)
- ✅ Simpler UI (one job, done well)
- ✅ Auto-formatted cards (no manual design)
- ✅ Export as image (social media ready)
- ✅ Free tier (viral growth)

---

## Viral Hooks

### Share Templates:

**Twitter:**
```
Just got 12 testimonials in 2 weeks.

Secret: Send clients a link. They fill a form. Done in 60 seconds.

No more awkward emails.

Try it free: [link]
```

**LinkedIn:**
```
Freelance tip: Get testimonials the easy way.

Instead of:
❌ "Hey, could you write a testimonial?"
❌ Wait 2 weeks
❌ Send reminder
❌ Get ignored

Do this:
✅ Send one link
✅ Client fills form in 60 seconds
✅ Auto-formatted testimonial card

I got 12 in 2 weeks.

Tool: [link]
```

### Content Ideas:
- "I asked 20 clients for testimonials. 15 responded. Here's my exact process."
- "The psychology of testimonial requests (and how to get 80% response rate)"
- "How to turn testimonials into $10k in sales (real case study)"

---

## Success Metrics

### Week 1 Target:
- 100 sign-ups
- 50 testimonial requests sent
- 20 testimonials submitted

### Month 1 Target:
- 500 users
- 1,000 testimonials collected
- 50 Pro upgrades ($1,450 revenue)

### Month 3 Target:
- 2,000 users
- 5,000 testimonials collected
- 200 Pro upgrades ($5,800 revenue)
- 20 Agency subscriptions ($180 MRR)

---

## Marketing Strategy

### Week 1: Launch
- Twitter thread: "I got 12 testimonials in 2 weeks"
- Reddit: r/freelance, r/Entrepreneur, r/SaaS
- Indie Hackers: "Built a testimonial collector"
- Product Hunt (aim for top 5)

### Week 2-4: Content
- Blog: "How to ask for testimonials (without being awkward)"
- YouTube: "I collected 50 testimonials in 30 days"
- Twitter: "15 testimonial request templates that work"
- LinkedIn: "Why your website has no testimonials (and how to fix it)"

### Month 2: SEO
- Keywords: "testimonial collector", "get testimonials", "testimonial request"
- Use cases: "For freelancers", "For agencies", "For SaaS"
- Templates: "Testimonial request email templates"

### Month 3: Partnerships
- Partner with freelance platforms (Upwork, Fiverr)
- Affiliate program (30% commission first year)
- Integration with portfolio tools (Notion, Webflow)

---

## Key Features Breakdown

### 1. Testimonial Request Link
**What it does:**
- Generates unique URL for each client
- Tracks who clicked, who submitted
- Reminder email after 3 days (Phase 2)

**Why it's better:**
- Clients can't ignore a link (vs email)
- One click vs "write something and email back"
- Mobile-friendly (fill out on phone)

### 2. Auto-Formatted Cards
**What it does:**
- Turns raw text into beautiful testimonial card
- Multiple styles (clean, dark, minimal, gradient)
- Includes photo, rating, name, role
- Export as image (1200x630, social media ready)

**Why it's better:**
- No design skills needed
- Professional look instantly
- Ready for website/social

### 3. Website Widget
**What it does:**
- Embed code (one line of JavaScript)
- Automatically pulls approved testimonials
- Responsive, customizable
- Real-time updates (no re-deploy)

**Why it's better:**
- Non-technical can install
- No manual updates (auto-sync)
- Looks professional

---

## Value Proposition

**For Freelancers:**
"Get testimonials from every client. 60-second process. No awkward asking."

**For Agencies:**
"Collect client feedback at scale. Auto-formatted, ready to publish."

**For SaaS:**
"Social proof for your landing page. Collect, format, embed in minutes."

**For Everyone:**
"Stop losing business because you have no testimonials."

---

## Design Mockup (Text Description)

### Landing Page

**Hero:**
```
Get Testimonials From Clients
In One Click

Send a link. They fill a form. You get a beautiful testimonial card.

No more awkward emails. No more waiting weeks.

[Try Free - No Credit Card]
```

**How It Works:**
1. Generate a unique link for your client
2. Client clicks → fills simple form (60 seconds)
3. You get auto-formatted testimonial card
4. Export as image or embed on your website

**Features Section:**
- One-click request links
- Auto-formatted cards
- Export as image
- Website widget
- 5-star ratings
- Client photos

**Pricing:**
- Free: 5 testimonials
- Pro: $29 one-time (unlimited)
- Agency: $9/month (teams, white-label)

---

### Dashboard UI

**Layout:**
```
┌────────────────────────────────────────┐
│  TestimonialPro                        │
│  [+ New Request] [Settings]            │
├────────────────────────────────────────┤
│                                        │
│  Testimonials (12)                     │
│  ┌──────────────────────────────────┐ │
│  │ ⭐⭐⭐⭐⭐  Sarah Chen           │ │
│  │ "Working with [You] was great!"  │ │
│  │ Submitted 2h ago                 │ │
│  │ [Approve] [Reject] [Edit]        │ │
│  └──────────────────────────────────┘ │
│                                        │
│  ┌──────────────────────────────────┐ │
│  │ ⭐⭐⭐⭐⭐  John Smith           │ │
│  │ "Excellent work, highly recommend"│ │
│  │ Approved 1 day ago               │ │
│  │ [Export] [Edit] [Archive]        │ │
│  └──────────────────────────────────┘ │
│                                        │
└────────────────────────────────────────┘
```

---

### Public Testimonial Form

**Layout:**
```
┌────────────────────────────────────────┐
│  [Logo] [Your Name] asked for feedback│
├────────────────────────────────────────┤
│                                        │
│  How would you rate your experience?  │
│  ⭐ ⭐ ⭐ ⭐ ⭐                       │
│                                        │
│  Share your feedback:                  │
│  ┌────────────────────────────────┐  │
│  │ Working with [Name] was        │  │
│  │ amazing. The project was...    │  │
│  └────────────────────────────────┘  │
│  200 characters minimum                │
│                                        │
│  Your name:                            │
│  [_________________________]           │
│                                        │
│  Your role & company (optional):       │
│  [_________________________]           │
│                                        │
│  Photo (optional):                     │
│  [Upload Image]                        │
│                                        │
│  [Submit Testimonial]                  │
│                                        │
└────────────────────────────────────────┘
```

---

## Unique Selling Points

### 1. Removal of Awkwardness
Instead of: "Hey, could you write me a testimonial?"  
You send: A link. Done.

### 2. Speed
Client fills out in 60 seconds vs writing email (never happens).

### 3. Professional Output
Raw text → Beautiful card (no design needed).

### 4. One-Time Payment
$29 forever vs $15-49/month competitors.

### 5. Social Media Ready
Export as image (1200x630) → Post on LinkedIn/Twitter.

---

## Technical Implementation Notes

### Testimonial Form (Public):
- No auth required
- Simple validation (min 200 chars)
- Photo upload to Supabase Storage
- Star rating (1-5)
- Mobile-optimized

### Dashboard:
- Real-time updates (Supabase subscriptions)
- Drag & drop reordering
- Bulk approve/reject
- Filter: pending, approved, archived

### Export as Image:
- HTML to Canvas (html2canvas library)
- Generate PNG (1200x630)
- Download or copy link

### Widget:
- Vanilla JS (no jQuery/React)
- Fetch from API: `/api/testimonials?user=abc123`
- Responsive CSS
- Customizable via data attributes

---

## Next Steps

1. Build MVP (3-4 hours)
   - Landing page
   - Link generator
   - Public form
   - Dashboard
   - Export

2. Deploy (5 min)
   - here.now (landing)
   - Vercel (app)

3. Launch (1 hour)
   - Twitter thread
   - Reddit posts
   - Indie Hackers

4. Iterate (ongoing)
   - Add Supabase backend
   - Stripe payments
   - Email reminders
   - Widget

---

**TestimonialPro: Get testimonials in one click.** ⭐
