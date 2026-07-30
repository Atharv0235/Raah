# Raah — Product Requirements Document (PRD)

> **Version:** 1.0  
> **Last Updated:** July 2026  
> **Project:** Raah — Free AI-Powered Career Guidance Platform  
> **Competitions:** Samsung Solve for Tomorrow 2026 (Theme: AI Living for India) + AWS AI for Bharat Hackathon  
> **Team:** System32 | Gwalior, Madhya Pradesh  

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [The Problem — Why Raah Exists](#2-the-problem--why-raah-exists)
3. [Target Users](#3-target-users)
4. [User Research — Primary Data](#4-user-research--primary-data)
5. [Product Vision & Mission](#5-product-vision--mission)
6. [What Raah Is NOT](#6-what-raah-is-not)
7. [Core Feature Modules](#7-core-feature-modules)
8. [The 15 Life Dimensions](#8-the-15-life-dimensions)
9. [The 10 Market Gaps Raah Fills](#9-the-10-market-gaps-raah-fills)
10. [Non-Functional Requirements](#10-non-functional-requirements)
11. [Privacy & Data Policy](#11-privacy--data-policy)
12. [Monetisation Model](#12-monetisation-model)
13. [Success Metrics (KPIs)](#13-success-metrics-kpis)
14. [Competitive Differentiation](#14-competitive-differentiation)
15. [Out of Scope](#15-out-of-scope)

---

## 1. Executive Summary

**Raah** (Hindi: रास्ता — "The Path") is a **free, AI-powered career guidance mobile platform** built exclusively for Indians aged **16–24** living in **tier-2 and tier-3 cities** who have never had access to a professional career counsellor.

The platform operates in **Hinglish** — the natural code-switched Hindi-English dialect of its users — and delivers three core capabilities in sequence:

1. **AI Career Conversation** — a dynamic, branching dialogue (not a quiz) that builds a 15-dimension profile of the user and outputs 3 personalised career paths ranked by fit
2. **Skill Gap Mapper** — maps the exact delta between the user's current state and their target role, then surfaces the best free resources ranked by impact-per-hour
3. **Hyperlocal Opportunity Feed** — a weekly-updated, personalised feed of remote internships, government schemes, competitions, and local hiring — all accessible from their city

> *"In India, your career is decided by your zip code and who your parents know. Raah changes that."*

---

## 2. The Problem — Why Raah Exists

### Scale of the Problem
- **1.4 crore (14 million) Indians turn 18 every year** and face the most consequential decision of their early life with essentially zero reliable guidance
- **95% of India's 16–24 population** has NO access to personalised career guidance
- India has a **counsellor-to-student ratio of 1:2,500–1:5,000** — one of the worst in the world (USA: 1:415)
- In tier-3 cities, the effective ratio is closer to **1:20,000+**
- Private career counsellors charge **₹2,000–5,000 per session** — 15–33% of a typical tier-3 family's monthly income
- A human counsellor sees **max 10 students/day** — mathematically impossible to serve 14M annually

### The 15 Compounding Problems

#### Problem 1 — Zero Physical Access in Tier-2/3 Cities
Qualified career counsellors in India are almost exclusively located in metro cities (Mumbai, Delhi, Bangalore, Hyderabad, Pune). Cities like Gwalior, Jhansi, Rewa, Satna, Morena have zero certified counsellors. A student in Gwalior who wants professional career guidance has no office to walk into, no number to call. The option simply does not exist.

#### Problem 2 — Career Counselling is a Social Taboo
In tier-2/3 India, seeking career counselling is perceived as a sign of failure. The cultural narrative: *"Agar baccha hoshiyaar hai toh usse guidance ki zaroorat kya?"* (If the child is smart, why does he need guidance?) Students don't seek help because asking would feel like admitting defeat in front of relatives.

#### Problem 3 — MCQ/Psychometric Tests Don't Capture Real Life
Every existing platform reduces guidance to a 50-question MCQ test. These fail because:
- They capture **stated preferences**, not actual behaviour
- Students answer with **social desirability bias** — picking what sounds impressive
- They **cannot ask follow-up questions** — a form is rigid
- They **miss all contextual constraints** — family, money, geography, culture
- They produce **generic archetypes** — 10,000 students all get "Data Scientist"
- They **detect no contradictions** — if a student says "I love people" and also "I hate group work," a form accepts both

#### Problem 4 — No Hinglish Self-Assessment Tool Exists
All self-assessment tools (MBTI, RIASEC, Holland Code, DISC) are Western frameworks built in English. There is no career self-assessment tool in Hinglish — the actual language of 16–24 year olds in non-metro India. Students who think in Hinglish complete English forms, misunderstand questions, and distrust advice that "feels foreign."

#### Problem 5 — The Cost Barrier Excludes the Most Needy
| Service | Cost |
|---|---|
| Private career counsellor | ₹2,000–5,000/session |
| Mindler package | ₹3,000–5,000 |
| iDreamCareer counselling | ₹1,500–4,000 |
| Study abroad consultants | ₹20,000–50,000+ |

The students who most need guidance are the ones least able to pay. Every paid platform's business model systematically excludes the most underserved users.

#### Problem 6 — Parents and Relatives Are the De Facto Advisors — And They're Wrong
The most common "career advisor" in tier-2/3 India is a well-meaning but catastrophically unqualified family member. Their career knowledge is from 1990–2010. They have zero awareness of modern roles (UX design, prompt engineering, growth marketing, no-code development). They push "safe" paths regardless of aptitude. 84% of Gwalior survey respondents said they had "no one to ask who actually understands my situation."

#### Problem 7 — Career Awareness is Catastrophically Limited
Most students in tier-2/3 India are aware of approximately 8–10 career paths: Doctor, Engineer, CA, Government Officer, Teacher, Lawyer, MBA, or "something in computers." The actual number of viable, accessible, well-paying career paths in 2026 is **over 500 and growing**. Careers almost no tier-3 student knows exist: UX/UI Designer, Data Analyst, Growth Marketer, Content Strategist, No-Code Developer, Prompt Engineer, Cybersecurity Analyst, Social Media Manager, E-commerce Operations Manager, Video Editor.

#### Problem 8 — Peer Pressure and FOMO Drive Wrong Decisions
The most common career "strategy" in tier-2/3 India: *"Sab engineering kar rahe hain, toh main bhi."* This is not a decision — it is social conformity. It fills colleges with students who hate their streams, fail exams, or graduate without any real skill.

#### Problem 9 — Guidance Exists Only for School, Not the 18–24 Segment
The Indian guidance ecosystem is built almost entirely for school students. After a student passes Class 12 — the guidance ecosystem disappears entirely. Nobody is building for the 2nd-year BBA student who realises they hate business, the engineering dropout who doesn't know what's next, or the 23-year-old graduate applying blindly on Naukri.

#### Problem 10 — Advice Is Generic, Never Personalised to Constraints
Even when guidance is available, it's generic. A 19-year-old in Gwalior with a sick parent at home, no laptop, basic English, and a family that expects a government job gets the same advice from Mindler as a 19-year-old in Bangalore with full support. Generic advice is worse than no advice — it creates false hope and wasted months.

#### Problem 11 — No Map From "What Career" to "What to Do Monday Morning"
Even the best career advice — "You should be a data analyst" — leaves the student with: "Okay... but now what? What do I learn? In what order? From which resource? What's free? How do I build experience with zero experience?" No platform answers these questions.

#### Problem 12 — The Digital Divide Cuts Off the Most Underserved
Existing platforms assume the user has a smartphone, reliable internet, can download a heavy app, and is comfortable with English. In tier-3 districts, many students use shared devices, have 2G/3G connectivity, and can barely afford data.

#### Problem 13 — Government Schemes Worth Crores Go Unclaimed
India has allocated thousands of crores toward skill development for 16–24 year olds. These schemes sit underutilised because students don't know they exist:
| Scheme | Benefit |
|---|---|
| PM Kaushal Vikas Yojana | Free skill training + ₹8,000 stipend |
| Startup India Seed Fund | Up to ₹20L for early startups |
| PM YUVA 2.0 | Entrepreneurship mentoring + ₹6,000/month |
| Central Sector Scholarship | ₹10,000–20,000/year for meritorious students |
| NITI Aayog AIM Fellowship | Research + innovation funding |

#### Problem 14 — Gender Bias Compounds Every Other Problem
For young women in tier-2/3 India, every problem above is amplified: family veto power is stronger for daughters, relocation is almost never permitted, "safe" careers are pushed harder, non-traditional careers face more resistance.

#### Problem 15 — Short-Term Financial Pressure Kills Long-Term Career Thinking
Many 18–24 year olds are in survival mode — they need income within 6–12 months. This pressure makes them grab the first available job rather than investing in skill-building. They spend 2–3 years in the wrong job, earning survival-level income, while the window to invest in their career closes.

---

## 3. Target Users

### Primary User Segments

| Segment | Age | Current Situation | Core Pain Point |
|---|---|---|---|
| **Class 10–12 Students** | 16–18 | Choosing stream, choosing college, total confusion | "Which stream should I take? Will it ruin my life?" |
| **12th Pass / Droppers** | 18–19 | Didn't crack JEE/NEET, don't know what else exists | "What do I do now? Is my life over?" |
| **Current College Students** | 19–22 | Chose stream under family pressure, now regret it | "Did I waste 2 years? Can I switch?" |
| **Recent Graduates** | 22–24 | Applying to everything on Naukri, getting rejected | "Am I unemployable? What am I doing wrong?" |

### User Persona 1 — Ankit, 19, Gwalior
- 12th pass, PCM, didn't crack JEE
- Father: government clerk; Mother: homemaker
- Family wants him to try JEE again or do B.Tech from a local college
- Spends 4 hours/day on gaming and YouTube
- No laptop, has a mid-range Android phone
- Never paid for career guidance; doesn't know what options exist beyond engineering
- **What Raah gives him:** Discovers game design/QA testing/esports content creation as viable paths; mapped from his gaming interest + 3-month skill plan + 5 remote internships he can apply to from Gwalior

### User Persona 2 — Priya, 21, Indore
- 2nd year B.Com student, chose commerce because of family pressure
- Genuinely interested in design and content but dismisses it as "not a real career"
- Family is conservative; relocating is not an option
- Basic English; comfortable in Hinglish
- **What Raah gives her:** Discovers Hindi content strategy + social media management as remote-first, family-compatible paths; skill gap mapped; government scheme (PM Kaushal Vikas) surfaced for free certification

### User Persona 3 — Rohan, 23, Bhopal
- Recent B.Sc. graduate; applying to everything on Naukri; zero callbacks
- Has applied to 200+ jobs in 6 months with no strategy
- Needs to start earning within 3 months due to family financial situation
- Has basic Python knowledge from college
- **What Raah gives him:** Identifies Data Entry + Excel Analyst as 3-month-to-income path; longer-term Data Analyst path mapped for 8 months out; specific job listings from Bhopal + remote options surfaced

---

## 4. User Research — Primary Data

**Survey conducted:** 45 people across Gwalior, all three user segments  
**Questions asked:**
1. "What is the one thing you wish someone would just tell you about your career?"
2. "Have you ever paid for or seriously looked for career guidance? What stopped you?"
3. "If you could ask one question to someone 5 years ahead of you, what would it be?"

**Key Findings:**
- **38 out of 45** said they had "no one to ask who actually understands my situation"
- **31 out of 45** had never paid for career guidance — primary reasons: cost and distrust of generic advice
- **Most common fear across all groups:** "What if I choose wrong and waste years?"
- This is not a content problem. It is a **personalised guidance problem** — unsolved for 95% of India's 18–24 population

---

## 5. Product Vision & Mission

### Vision
Every Indian aged 16–24, regardless of city, family background, or financial situation, has access to a trusted, personalised AI career counsellor.

### Mission
*"Give every Indian aged 16–24 a free, personalised AI career counsellor — in the language they think in, built for the city they actually live in."*

### Core Principle
The student **never pays**. Every core feature — the AI conversation, the gap analysis, the opportunity feed — is permanently free. Monetisation comes from institutional and employer demand, not from the student.

---

## 6. What Raah Is NOT

- ❌ NOT a quiz or psychometric assessment (no MCQs, no MBTI, no RIASEC forms)
- ❌ NOT a static PDF report generator
- ❌ NOT a job portal (it guides students toward the right jobs, but is not a marketplace)
- ❌ NOT a mental health or therapy platform
- ❌ NOT a college admission platform
- ❌ NOT a coaching platform or EdTech content library
- ❌ NOT metro-first or English-first
- ❌ NOT a one-time-session platform — it stays with the student through the journey

---

## 7. Core Feature Modules

### Module 1 — AI Career Conversation Engine

**Priority:** P0 — Core product  
**Status:** To build (Month 1)

**What it does:**  
A real, dynamic, branching back-and-forth conversation — powered by Claude API (Anthropic) — that understands the user's actual life, not just their stated preferences. The conversation builds a 15-dimension profile through natural Hinglish dialogue and outputs 3 personalised, ranked career paths.

**Conversation Architecture:**

**Step 1: Entry & Calibration (3 questions, 60 seconds)**
- Age and current status (studying / passed out / working)
- City / district
- Language preference (Hinglish / Hindi / English)

No email registration. No long forms. The conversation IS the profile-building.

**Step 2: Opening Question — Designed to Unlock**
*"Bata mujhe — last 2 saalo mein ek moment yaad karo jab tumhe kuch karte waqt time ka pata hi nahi chala. Kya tha wo?"*
This is open-ended, backward-looking, constraint-free, and emotionally engaging.

**Step 3: Branching Conversation — Adaptive, Not Linear**
The AI does not follow a fixed script. Every response shapes the next question. The system maintains a growing user model that gets richer with every exchange.

**Step 4: Constraint Layer**
After interest/skill exploration, the AI probes real-world constraints through natural conversation:
- Family situation and veto power
- Financial constraints and timeline
- Geographic mobility
- Digital access
- Communication confidence

**Step 5: Contradiction Detection & Resolution**
When two answers contradict each other, the AI surfaces it: *"Ek interesting cheez notice ki — tumne bola tha logo ke saath kaam karna pasand hai, but group projects frustrating lagte hain..."*

**Step 6: Synthesis & Output**
After 10–15 exchanges, the AI generates:
1. 3 ranked career paths (specific role title, salary range, "why this fits you")
2. Honest tradeoffs for each path
3. #1 skill gap between user and best-fit path
4. First step — one specific, doable action this week

**Output Example:**
```
BEST FIT: Digital Marketing Executive
Why: Tumhara creative thinking, data curiosity, aur Hinglish communication strength
Starting salary: ₹2.5–4L (Gwalior/remote)
Honest tradeoff: Irregular hours, results-oriented pressure
Your #1 gap: No portfolio / no demonstrated work
Your first step this week: Create a 3-post Instagram strategy for a local business
```

**Technology:** Claude API (Anthropic) — chosen for long-context, nuanced, instruction-following conversations  
**Prompt engineering:** Built around 10 most common confusion archetypes from user research

---

### Module 2 — Skill Gap Mapper

**Priority:** P0 — Core product  
**Status:** To build (Month 2)

**What it does:**  
Once the career destination is identified, maps the precise distance between where the student is today and where they need to be for that role.

**What it surfaces:**
- Specific **technical skills** missing (e.g., "You need SQL, Excel, and basic Python for a Data Analyst role")
- **Soft skills** gaps (e.g., "Client communication is critical — here's how to build it")
- **Certifications** to pursue — free-first, then affordable (Google Career Certs, NPTEL, Coursera financial aid)
- **Projects** to build to demonstrate capability
- **Portfolio requirements** for the specific role

**Prioritisation logic:**  
Resources are ranked by **impact per hour** — not alphabetically or by popularity. The student sees what to learn FIRST.

**Technology:**
- **O*NET career ontology** — comprehensive role definitions (free, open dataset)
- **NCS (National Career Service) portal** — Indian-specific salary + skill benchmarks
- **Custom ML model (PyTorch)** — maps user profile against role requirements
- **Live job description scraping** — extracts what employers are actually asking for today

---

### Module 3 — Hyperlocal Opportunity Feed

**Priority:** P0 — Core product  
**Status:** To build (Month 2)

**What it does:**  
A weekly-updated, personalised feed of opportunities the student can actually access from their city.

**Feed Categories:**

| Category | Examples | Why Tier-2/3 Specific |
|---|---|---|
| Remote Internships | Internshala remote roles | No relocation required |
| Government Schemes | PM Kaushal Vikas Yojana, Startup India, NITI Aayog fellowships | Most students never know these exist |
| Competitions & Hackathons | Prize money + portfolio building simultaneously | Income + credibility simultaneously |
| Local Companies Hiring | Gwalior/nearby city companies | Not just the national Naukri database |
| Free Certification Tracks | NPTEL, Google Career Certs, Coursera financial aid | Zero cost, high credibility |
| College-Specific Opportunities | Scholarships, exchange programs by institution | Tailored to enrollment |

**Ranked by:** How reachable this specific student is for this specific opportunity  
**Updated:** Every 7 days. Live data, not static lists.

**Data Sources:**
- Internshala API (live remote internship listings)
- Government scheme database (PM Kaushal Vikas, Startup India, PM YUVA, NITI Aayog AIM)
- Local company scraper (city-specific hiring data)
- Free certification aggregator (NPTEL, Google, Coursera financial aid programs)

---

### Module 4 — Hinglish Conversational Interface

**Priority:** P0 — Core to all other modules  
**Status:** Foundation — built first

**What it does:**  
The entire app — every prompt, every response, every career path description — is delivered in Hinglish: the natural code-switched Hindi-English dialect of tier-2 India aged 16–24.

**Why this is a separate module, not just a "feature":**  
Language is the product's core trust mechanism. When guidance happens in a language that doesn't feel like yours, the emotional resonance of "I feel understood" disappears — and without that trust, the user won't act on the advice.

**Technology:**
- **Bhashini API (Government of India)** — free multilingual TTS + translation
- Supports Hinglish, formal Hindi, and 22+ regional languages for future scale
- Voice output option — user can listen to career plan in Hinglish

---

### Module 5 — Progress Tracker & Accountability Loop

**Priority:** P1 — Post-MVP  
**Status:** To build (Month 3)

**What it does:**  
After the session, Raah doesn't abandon the user with a PDF. It stays:
- Weekly push notification check-ins: "Did you complete that SQL tutorial?"
- Milestone celebrations when skills are gained
- Feed updates when new relevant opportunities appear
- Re-conversation option: "My situation changed — let's re-assess"

**Why this matters:**  
The biggest failure mode of every career platform is: student gets advice → closes app → does nothing. The accountability loop is what turns advice into action.

**Technology:** Firebase Cloud Messaging (weekly push notifications)

---

### Module 6 — IVR Voice Interface *(Year 3 — Future)*

**Priority:** P3 — Long-term  
**Status:** Planned for Year 3

**What it does:**  
For students without smartphones or reliable data — Raah accessible via plain IVR phone call.
- Delivered through state government employment exchange partnerships
- Conversation happens entirely over voice, in Hindi
- Zero smartphone or data required

This extends Raah's reach to below the tier-3 smartphone line.

---

## 8. The 15 Life Dimensions

These are the 15 dimensions Raah's AI conversation tests through natural Hinglish dialogue. Every MCQ test on the market tests fewer than 5 of these. Raah tests all 15.

| # | Dimension | What It Measures | How Raah Tests It |
|---|---|---|---|
| 1 | **Family Pressure & Veto Power** | Who actually has veto over the career decision | "Agar tumhari family ne ek career suggest kiya jo tumhe pasand nahi, kya tum 'no' bol sakte ho?" |
| 2 | **Financial Situation & Household Income** | Real income context and financial pressure | "Agar 6 mahine unpaid internship karni ho, ghar pe financially koi problem nahi hogi?" |
| 3 | **Geographic Mobility** | Whether relocation is actually possible | "Bangalore mein ₹4L job mile — kya tum kal jaa sakte ho? Kya rokta hai?" |
| 4 | **Parental Strictness & Social Conservatism** | How conservative the family environment is | Indirect: "Agar tum creative field mein jaana chahte ho — ghar pe kya bolenge?" |
| 5 | **Financial Liability** | Whether dependents exist (siblings, sick parents, loans) | "Ghar mein koi situation hai jisme tumhe jaldi kuch kamana zaroori ho?" |
| 6 | **Risk Appetite vs. Stability Need** | Real risk tolerance (not stated preference) | Scenario: "Govt job ₹3L guaranteed OR startup ₹5L but unstable — kaunsa loge?" |
| 7 | **Academic Background & Real Capability** | What they can actually do (not just marks) | "Ek kaam batao jo tumne apne aap seekha ho — koi ne sikhaya nahi" |
| 8 | **Social Capital** | Actual network: relatives in relevant industries, alumni connections | "Kya tumhari family ya friends mein koi hai jo uss field mein kaam karta ho?" |
| 9 | **Learning Style & Self-Discipline** | Self-directed learning capability vs. needing structure | "Tune kabhi koi online course shuru kiya? Complete kiya? Kya hua?" |
| 10 | **Peer Influence & FOMO Pressure** | How much peer group distorts career thinking | "Tere dosto mein se kaun log kya kar rahe hain? Kabhi laga ki unhi ke path pe jaao?" |
| 11 | **Interest Authenticity** | Real interests vs. socially desirable stated interests | "Agar 4 ghante free ho aur phone bhi hai — kya karta hai tu actually?" |
| 12 | **Communication Confidence & English Fluency** | English proficiency level (unlocks/blocks entire career paths) | Observed implicitly + direct: "English mein client se baat karna — comfortable feel karte ho?" |
| 13 | **Short-Term Income Need vs. Long-Term Ambition** | Timeline pressure — survival mode vs. planning mode | "₹15,000/month ki job jaldi, ya 1-2 saal invest karo aur ₹40,000/month se shuru karo?" |
| 14 | **Past Failure & Self-Confidence Level** | Psychological state — demoralized vs. confident | "Ek cheez jo tumne try ki aur nahi hua — usne tumhare baare mein kya sochna change kiya?" |
| 15 | **Digital Access & Technology Comfort** | Laptop availability, internet quality, digital tool comfort | "Ghar pe laptop hai? Internet kaisa hai — fast hai ya slow?" |

---

## 9. The 10 Market Gaps Raah Fills

| Gap | Problem in Market | Raah's Solution |
|---|---|---|
| 1 | Form/Quiz vs. Conversation | Every platform uses fixed MCQ forms | Dynamic branching conversation that adapts to every answer |
| 2 | 18–24 Post-School Segment Ignored | Mindler stops at 18; CollegeDekho stops at enrollment; Naukri requires knowing what you want | Built specifically for 16–24, especially post-school |
| 3 | Tier-2/3 Localisation | All platforms built in Bangalore for English users | Built from Gwalior for tier-2 users; remote-first paths, family constraints, local hiring |
| 4 | Language Gap | All major platforms English-first; no Hinglish | Native Hinglish from prompt level up |
| 5 | Guidance-to-Action Gap | Every platform ends at the report | Gap Closer + Opportunity Feed + Accountability Loop answer "what now?" |
| 6 | Cost/Access Gap | ₹2,000–5,000 per session excludes 95% of users | Permanently free — no freemium bait |
| 7 | Live Data Gap | Static career databases months out of date | NCS portal + Internshala API + weekly-refreshed feed |
| 8 | Stream Decision (16–18) Gap | Mindler exists but is expensive, English-first, metro-biased | First-class stream decision support for Class 10–11 students |
| 9 | Government Scheme Awareness | Zero platforms surface government schemes | First-class feature in Opportunity Feed, matched to eligibility |
| 10 | Privacy Gap | Most platforms monetise user data through employer partnerships | On-device session data; anonymised signals only; explicit consent required |

---

## 10. Non-Functional Requirements

### Performance
- App load time: **< 3 seconds** on a 3G connection
- AI conversation response time: **< 4 seconds per turn**
- Opportunity feed load time: **< 2 seconds**
- App must be usable on **entry-level Android devices** (2GB RAM, Android 9+)
- App size: **< 30MB** initial download

### Availability
- **99.5% uptime** target (Raah is a free service, not mission-critical infrastructure)
- Graceful degradation: if Claude API is unavailable, cached conversation flows can serve basic guidance
- Opportunity feed: cached version served if live APIs unavailable

### Scalability
- Year 1: support **1,000 concurrent users**
- Year 2: support **50,000 concurrent users**
- Year 3: support **500,000 concurrent users**

### Security
- All API calls over HTTPS
- Conversation data encrypted on-device during session
- No raw conversation content stored on server without explicit user consent
- Only anonymised preference signals sent to AI model
- GDPR-equivalent data practices even though current law doesn't require it (trust building)

### Accessibility
- Minimum font size 16px for readability on small screens
- High contrast mode support
- Voice output for all career plan content (Bhashini TTS)
- Works on 2G connections (text-first, no video streaming)

---

## 11. Privacy & Data Policy

### Core Principle
**All conversation data stays on-device during the session.** No personal data is stored without explicit consent.

### What Is and Is NOT Stored

| Data Type | Stored? | Where |
|---|---|---|
| Name, email, phone | Only if user explicitly creates account | PostgreSQL (encrypted) |
| Conversation transcript | NOT stored on server | On-device session only |
| Career preferences (anonymised) | Yes — for model improvement | PostgreSQL (anonymised, no PII) |
| City and age bracket | Yes — for opportunity feed matching | PostgreSQL |
| Opportunity feed interactions | Yes — for personalisation | Redis cache |
| Financial information | NEVER stored | — |

### User Rights
- Right to delete all data at any time
- Right to export their career path summary
- No data shared with employers without explicit opt-in
- No ads. No tracking. No selling data.

---

## 12. Monetisation Model

### Core Principle: Student Never Pays

| Tier | Who | Price | What They Get |
|---|---|---|---|
| **Free (Student)** | Any 16–24 student | ₹0 forever | Full AI conversation, 3 career paths, gap analysis, weekly opportunity feed, Hinglish interface, accountability check-ins |
| **Raah Pro (Student)** | Students with some income | ₹99/month or ₹799/year | Unlimited re-conversations, mentor match (real professional), AI resume builder, mock interview AI, priority alerts, WhatsApp integration |
| **Raah for Colleges** | Institutions | ₹50,000–2,00,000/year | Placement dashboard, bulk onboarding, employer-facing reports, custom opportunity feed, NAAC data |
| **Raah for Employers** | Companies | Performance-based | Talent pipeline access, skill market data, campus pre-screening |
| **Govt / NSDC** | Government | Grant-funded / revenue share | IVR voice version, employment exchange integration, PM scheme awareness layer, outcome data |

### Revenue Projections (Conservative)

| Year | Free Users | Pro Subscribers (2% conversion) | College Partners | Revenue |
|---|---|---|---|---|
| Year 1 | 10,000 | 200 @ ₹799/yr | 5 colleges @ ₹75k avg | ~₹5.35L |
| Year 2 | 500,000 | 10,000 @ ₹799/yr | 100 colleges @ ₹1L avg | ~₹1.8 crore |
| Year 3 | 50,00,000 | 1,00,000 @ ₹799/yr | 1,000 colleges + Govt contract | ~₹25+ crore |

---

## 13. Success Metrics (KPIs)

### Product Health

| Metric | Target (Month 3) | Target (Year 1) |
|---|---|---|
| Conversation completion rate | > 70% | > 80% |
| Average session length | 8–15 minutes | 10–12 minutes |
| Opportunity feed click-through rate | > 25% | > 35% |
| Weekly active users (returning) | 40% of total | 55% of total |
| NPS Score | > 50 | > 65 |
| Users who take action after session (self-reported) | > 40% | > 60% |

### Impact Metrics

| Metric | Year 1 Target |
|---|---|
| Total students guided | 10,000 |
| Cities reached | 10+ tier-2/3 cities in MP |
| Average time to career clarity (self-reported) | < 1 session vs. 6–12 months previously |
| Government scheme applications surfaced | 500+ |
| Free certifications started via Raah | 2,000+ |

---

## 14. Competitive Differentiation

| Feature | Raah | Mindler | iDreamCareer | CollegeDekho | Naukri | Offline Counsellor |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Free to student | ✅ | ❌ | ❌ | Partial | ✅ basic | ❌ |
| Conversational AI (not quiz) | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ human |
| Serves age 16–18 | ✅ | ✅ | ✅ | Partial | ❌ | ✅ |
| Serves age 18–24 (post-school) | ✅ | ❌ | Partial | Partial | ✅ | ✅ |
| Hinglish / Hindi first | ✅ | ❌ | ❌ | ❌ | ❌ | Partial |
| Tier-2/3 city focus | ✅ | ❌ | Partial | ❌ | ❌ | ❌ |
| Live job market data | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| Skill gap analysis | ✅ | ❌ | ❌ | ❌ | Partial | Partial |
| Hyperlocal opportunity feed | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Government scheme surfacing | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| On-device privacy | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Accountability loop | ✅ | ❌ | ❌ | ❌ | ❌ | Partial |
| Score | **17/17** | 4/17 | 5/17 | 4/17 | 5/17 | 8/17 |

---

## 15. Out of Scope

The following are explicitly NOT in scope for MVP (Months 1–3):

- ❌ iOS native app (PWA first, native app in Year 2)
- ❌ IVR voice interface (Year 3)
- ❌ College B2B dashboard (Year 1 Q3)
- ❌ Employer talent pipeline (Year 1 Q4)
- ❌ Resume builder (Raah Pro — Year 1 Q2)
- ❌ Mock interview AI (Raah Pro — Year 1 Q2)
- ❌ Mentor matching (Raah Pro — Year 1 Q2)
- ❌ Regional language expansion beyond Hinglish/Hindi (Year 2)
- ❌ Any mental health or crisis intervention features
- ❌ LifeLink emergency response system (separate project — AWS Hackathon)

---

*Raah | Samsung Solve for Tomorrow 2026 + AWS AI for Bharat Hackathon*  
*Team System32 | Gwalior, MP | June 2026*
