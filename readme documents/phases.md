# Raah — Development Phases

> **Version:** 1.0  
> **Last Updated:** July 2026  
> **Project:** Raah — Free AI-Powered Career Guidance Platform  
> **Timeline:** 3-Month Prototype → Year 1 Scale → Year 3 National  

---

## Overview

Raah is built in phases to ensure each layer works perfectly before adding the next. The strategy: **build the conversation engine first** (the hardest, most valuable part), **prove it works with real users**, then add the surrounding infrastructure.

```
Phase 0: Foundation Setup              Week 1      (Before any feature)
Phase 1: AI Conversation Engine        Month 1     (Core product)
Phase 2: Gap Mapper + Opportunity Feed Month 2     (Value layers)
Phase 3: Integration + Real User Test  Month 3     (Polish + launch)
Phase 4: Post-Launch + Iteration       Months 4-6  (Based on real data)
Phase 5: City Scale                    Year 1 Q3   (10,000 users)
Phase 6: State Scale                   Year 2      (500,000 users)
Phase 7: National Scale                Year 3      (1.4 crore users)
```

---

## Phase 0 — Foundation Setup
**Duration:** Week 1 (Before building anything)  
**Goal:** Set up the project structure, tooling, and environments so the team can work efficiently  

### Tasks

#### Repository Setup
- [ ] Create GitHub organisation: `raah-app`
- [ ] Create repos: `raah-app` (React Native), `raah-backend` (FastAPI), `raah-infra` (Docker/CI)
- [ ] Set up branch protection rules on `main` and `develop`
- [ ] Create `.github/CODEOWNERS` file
- [ ] Set up GitHub Actions: lint + test on every PR

#### Project Documentation (This Folder!)
- [ ] Create `readme documents/` folder
- [ ] Write `prd.md` — Product Requirements Document
- [ ] Write `architecture.md` — Technical Architecture
- [ ] Write `rules.md` — Coding Standards & AI Boundaries
- [ ] Write `phases.md` — This document
- [ ] Write `systemPrompt.md` — Raah AI System Prompt
- [ ] Write `todo.md` — Current sprint tasks

#### Backend Foundation
- [ ] Initialize FastAPI project with folder structure from `architecture.md`
- [ ] Set up Docker Compose: FastAPI + PostgreSQL + Redis
- [ ] Configure Alembic for migrations
- [ ] Set up Ruff + Black + mypy for code quality
- [ ] Create `.env.example` with all required environment variables
- [ ] Write `GET /health` endpoint (returns 200 OK)
- [ ] Set up Sentry for error tracking
- [ ] Apply for O*NET API key
- [ ] Apply for Bhashini API key (bhashini.gov.in)
- [ ] Apply for Internshala Partner API access

#### Frontend Foundation
- [ ] Initialize React Native project
- [ ] Set up TypeScript strict mode
- [ ] Configure ESLint + Prettier
- [ ] Set up folder structure from `architecture.md`
- [ ] Configure `react-native-mmkv` with encryption
- [ ] Set up React Navigation with initial screens
- [ ] Create design system: `constants/colors.ts`, `constants/fonts.ts`, `constants/dimensions.ts`

#### AWS Setup
- [ ] Create AWS account / organization
- [ ] Set up IAM roles with least-privilege access
- [ ] Launch RDS PostgreSQL instance (db.t3.micro for dev)
- [ ] Launch ElastiCache Redis instance (cache.t2.micro for dev)
- [ ] Set up S3 bucket for assets
- [ ] Configure Route 53 for domain (raah.app)

### Deliverable
A working skeleton: `GET /health` returns 200. React Native app runs on Android emulator. PostgreSQL + Redis connected. Bhashini + O*NET API keys obtained.

---

## Phase 1 — AI Career Conversation Engine
**Duration:** Month 1 (Weeks 2–5)  
**Goal:** Build and perfect the core conversation experience. A user can have a complete Hinglish career conversation and receive 3 personalised career paths.  
**This is the most important phase. Everything else depends on this working perfectly.**

### Week 2 — Claude Integration + Prompt Engineering

#### Backend
- [ ] Install `anthropic` Python SDK
- [ ] Create `claude_client.py` with async wrapper
- [ ] Implement conversation context management (sliding window of 15 messages)
- [ ] Write `POST /api/v1/conversation/message` endpoint
- [ ] Implement streaming response (don't wait for full completion)
- [ ] Set up Redis session store for conversation context (24h TTL)

#### System Prompt (Critical)
- [ ] Write complete system prompt in `systemPrompt.md` (see that file for full content)
- [ ] Test system prompt against all 10 confusion archetypes from user research
- [ ] Implement prompt builder: `prompt_builder.py`
  - Injects: conversation history, profile state, user's city, language preference
  - Injects: current conversation stage (onboarding / exploration / constraints / synthesis)
- [ ] Implement conversation stage detection logic

#### Testing Conversation Quality (Internal)
- [ ] Test with Ankit persona (12th fail, Gwalior, gaming interest)
- [ ] Test with Priya persona (B.Com student, conservative family, no relocation)
- [ ] Test with Rohan persona (graduate, Naukri rejections, needs income fast)
- [ ] Test contradiction detection: does AI catch "I like people but hate group work"?
- [ ] Test constraint capture: does AI probe family, finances, geography naturally?
- [ ] Test Hinglish quality: does it sound like a peer, not a robot?
- [ ] Iterate on system prompt until all 10 archetypes produce good conversations

### Week 3 — Onboarding + Profile Extraction

#### Backend
- [ ] Create onboarding flow endpoint: `POST /api/v1/conversation/start`
  - Input: age_bracket, city, language_preference
  - Output: session_id, welcome_message
- [ ] Build `profile_extractor.py`:
  - Extracts dimension values from conversation text
  - Updates profile state after each message
  - Tracks profile completeness (0–100%)
- [ ] Build `contradiction_detector.py`:
  - Maintains a list of stated preferences per session
  - Flags when two statements contradict
  - Returns contradiction flag to orchestrator for inclusion in next prompt

#### Frontend
- [ ] Build `OnboardingScreen`:
  - Question 1: "Tumhari age kya hai?" (16-18 / 19-22 / 22-24)
  - Question 2: "Kaunse city mein ho?" (text input with autocomplete)
  - Question 3: "Kis language mein baat karna chahoge?" (Hinglish / Hindi / English)
  - No email, no name, no account creation
- [ ] Build `ConversationScreen`:
  - `react-native-gifted-chat` implementation
  - Streaming text display (words appear as Claude generates them)
  - Typing indicator during AI response
  - Voice output button per message (triggers Bhashini TTS)
  - Input: text keyboard + optional voice input

### Week 4 — Career Path Engine

#### Backend
- [ ] Set up O*NET API integration (`onet_client.py`)
  - Fetch career definitions by keyword + RIASEC code
  - Cache responses in Redis (30-day TTL)
- [ ] Build semantic career matching with sentence-transformers
  - Generate embeddings for all ~500 relevant O*NET careers
  - Store in Pinecone vector DB
  - Query with user profile embedding
- [ ] Set up NCS salary scraper (`ncs_scraper.py`)
  - Scrape NCS portal for salary data by role + city tier
  - Store in `salary_benchmarks` PostgreSQL table
  - Schedule quarterly refresh via Celery
- [ ] Build `path_ranker.py`:
  - Take top 20 semantic matches
  - Filter by profile constraints (mobility, English requirement, financial timeline)
  - Score by fit
  - Select top 3
  - Generate honest tradeoffs via Claude (separate API call)
  - Generate "first step this week" recommendation

#### Frontend
- [ ] Build `CareerPathScreen`:
  - Display 3 ranked paths in order
  - Each path shows: role title, salary range, why-it-fits explanation, honest tradeoffs
  - "Select This Path" button triggers gap mapper
  - "Talk More" button returns to conversation for clarification

### Week 5 — Polish + Internal Testing

- [ ] Internal testing with 5 classmates (full end-to-end)
- [ ] Iterate on conversation prompts based on feedback
- [ ] Fix all P0 bugs from internal testing
- [ ] Implement basic analytics: session start, completion rate, path selection
- [ ] Add graceful error handling for Claude API downtime
- [ ] Ensure conversation screen works smoothly on low-end Android (Redmi 9/10 level)

### Phase 1 Deliverable
A working conversation that:
- ✅ Onboards a user in 60 seconds (3 questions)
- ✅ Has a natural 10–15 turn Hinglish conversation
- ✅ Detects contradictions and probes all 15 life dimensions
- ✅ Generates 3 personalised career paths with honest tradeoffs
- ✅ Works on 3G connection on mid-range Android

---

## Phase 2 — Skill Gap Mapper + Hyperlocal Opportunity Feed
**Duration:** Month 2 (Weeks 6–9)  
**Goal:** After career path selection, give the user a precise action plan AND a feed of opportunities they can act on today.

### Week 6 — Skill Gap Mapper

#### Backend
- [ ] Build `skill_analyzer.py`:
  - For the selected path: fetch required skills from O*NET
  - For the user profile: extract stated skills from conversation
  - Compute delta: skills needed - skills user has = skill gaps
- [ ] Build `resource_ranker.py`:
  - Fetch free resources for each skill gap (NPTEL, Google Career Certs, Coursera financial aid, YouTube playlists)
  - Rank by **impact per hour** (not alphabetically)
  - Impact scoring: (skill_importance_for_role × free_status × time_to_complete) / estimated_hours
- [ ] Train basic PyTorch skill gap model:
  - Input: user profile features (15 dimensions as vectors)
  - Output: skill gap probability scores for common skills
  - Dataset: O*NET skill requirements × simulated profiles
- [ ] Create `POST /api/v1/gap/analyse` endpoint

#### Frontend
- [ ] Build `GapMapperScreen`:
  - Header: "Tum _____ banna chahte ho. Yahan se wahan jaane ke liye..."
  - Ranked skill gap list (most important first)
  - Each skill: name, why it matters, best free resource, estimated hours
  - Colour coding: Easy (green), Medium (yellow), Hard (red) to close
  - Progress tracking: checkboxes for completed skills

### Week 7 — Government Scheme Database

- [ ] Build `govt_schemes` PostgreSQL table
- [ ] Populate with all major schemes:
  - PM Kaushal Vikas Yojana (PMKVY)
  - Startup India Seed Fund Scheme
  - PM YUVA 2.0 Entrepreneurship Program
  - Central Sector Scholarship Scheme
  - NITI Aayog Atal Innovation Mission Fellowship
  - NSDC Skill India Portal schemes
  - State-level schemes for MP (MPSSDEGB, etc.)
- [ ] Build eligibility matcher:
  - Input: user age bracket, enrollment status, city, family income bracket (if provided)
  - Output: schemes the user qualifies for, ranked by benefit value
- [ ] Build scheme display in Opportunity Feed: scheme name, benefit, eligibility, apply link

### Week 8 — Internshala Integration + Local Scraper

#### Backend
- [ ] Build `internshala_client.py`:
  - Integrate Internshala Partner API
  - Fetch remote internships: filtered by domain (matched to user's chosen career path)
  - Data: title, company, stipend, duration, skills, apply link
  - Cache in Redis (7-day TTL)
- [ ] Build `local_scraper.py`:
  - Targets: local job ads for Gwalior, Indore, Bhopal, Jabalpur, Jhansi
  - Sources: Naukri city filter + local Facebook job groups + local newspaper portals
  - Scrape weekly via Celery Beat
- [ ] Build `feed_engine.py`:
  - Aggregates: Internshala results + govt schemes + local jobs + competitions
  - Ranks by profile reachability score
  - Output: top 15 opportunities per week
- [ ] Schedule Celery Beat task: every Sunday 2 AM IST

#### Frontend
- [ ] Build `OpportunityFeedScreen`:
  - Category filter tabs: All / Remote / Govt Scheme / Local / Competition
  - Each card: title, organisation, stipend/benefit, deadline, apply button
  - Tag system: "Remote ✓", "Free ✓", "Freshers OK ✓", "Hindi OK ✓"
  - Pull-to-refresh
  - Empty state: "Abhi tumhare liye koi matching opportunity nahi mili. Kal check karo!"

### Week 9 — Bhashini Integration + Voice Output

- [ ] Integrate Bhashini API for TTS
  - Every conversation message has a voice output button
  - Every career path description can be listened to
  - Every skill gap explanation has voice output
- [ ] Test voice quality: does Hinglish TTS sound natural?
- [ ] Add language switching: Hinglish / formal Hindi / English throughout app
- [ ] Test full Phase 2 flow end-to-end

### Phase 2 Deliverable
After selecting a career path, the user gets:
- ✅ A ranked list of exactly what to learn, with the best free resource for each
- ✅ Government schemes they specifically qualify for
- ✅ 10–15 real, current remote internships/local jobs in their domain
- ✅ Voice output for all career plan content
- ✅ Weekly feed refresh scheduled

---

## Phase 3 — Integration + Real User Testing
**Duration:** Month 3 (Weeks 10–13)  
**Goal:** Integrate all three layers into one seamless flow, test with 30 real users, capture reactions, polish for demo.

### Week 10 — End-to-End Integration

- [ ] Connect all three layers into one continuous flow:
  Onboarding → Conversation → Career Paths → Gap Mapper → Opportunity Feed → Accountability Loop
- [ ] Implement deep linking between sections
- [ ] Add bottom tab navigation: Chat / Feed / My Progress
- [ ] Build `ProgressScreen`:
  - User's selected career path
  - Skill gap checklist with progress bars
  - Last 3 opportunities they viewed
  - "Re-start conversation" button
- [ ] Implement FCM push notifications:
  - Weekly feed refresh notification
  - "Did you complete that skill?" weekly check-in
- [ ] Build `SettingsScreen`:
  - Language preference (change anytime)
  - Notification preferences
  - Delete all my data button (with confirmation)

### Week 11 — Real User Testing (30 Users)

**User selection:**
- 10 users: 12th pass / droppers (18–19) from Gwalior
- 10 users: current college students (19–22) from Gwalior + nearby
- 10 users: recent graduates (22–24) from Gwalior + nearby

**Testing protocol:**
- Each user goes through the full flow independently (no hand-holding)
- Observe: where do they hesitate? Where do they drop off?
- Capture: reaction video when they see their personalised career path for the first time
- Post-session: 5-question survey (NPS + open feedback)

**Key questions to answer:**
- Does the AI feel like a real conversation, or does it feel like a form?
- Do users understand the career paths without explanation?
- Do the skill gaps feel actionable or overwhelming?
- Do any opportunities resonate as "actually reachable for me"?
- Would they share Raah with a friend?

### Week 12 — Iteration Based on User Feedback

- [ ] Fix all P0 and P1 bugs from user testing
- [ ] Revise conversation prompts based on drop-off patterns
- [ ] Simplify career path output if users found it overwhelming
- [ ] Improve gap mapper UX based on feedback
- [ ] Tune opportunity feed relevance based on click-through behaviour
- [ ] Update Hinglish phrasing based on what sounded unnatural
- [ ] Performance optimisation: app must feel snappy on Redmi 9

### Week 13 — Demo Preparation + Launch

- [ ] Record demo video (for Samsung Solve for Tomorrow submission)
- [ ] Prepare live demo: judge can sit and talk to Raah on the spot
- [ ] Build analytics dashboard: session completions, path selections, feed interactions
- [ ] Write `todo.md` for Phase 4 based on findings
- [ ] Deploy to production: raah.app

### Phase 3 Deliverable
- ✅ 30 real users tested the full flow
- ✅ Reaction videos captured (especially the "personalised path" moment)
- ✅ Live demo ready for judges
- ✅ App deployed to raah.app
- ✅ All three layers integrated into a seamless flow

---

## Phase 4 — Post-Launch Iteration
**Duration:** Months 4–6  
**Goal:** Use real usage data to refine the product before scaling.

### Month 4 — Data Collection + Analysis

- [ ] Analyse conversation transcripts (anonymised): which confusion patterns is the AI handling poorly?
- [ ] Session completion rate analysis: where do users drop off?
- [ ] Opportunity feed click-through: which opportunity types get engagement?
- [ ] User feedback prompts: 1 question after session completion
- [ ] A/B test: casual Hinglish vs. slightly more formal Hinglish → which gets higher completion?

### Month 5 — Feature Refinement

- [ ] Expand career ontology: add careers that users are asking about but Raah doesn't cover
- [ ] Improve contradiction detection: what patterns are being missed?
- [ ] Add "my situation changed" flow: re-conversation starting from existing profile
- [ ] Build Raah Pro waitlist: mentor match + resume builder (for monetisation pipeline)
- [ ] Add WhatsApp share: user can share their career path summary

### Month 6 — College Partnerships

- [ ] Reach out to 10 Gwalior-area colleges for placement cell partnerships
- [ ] Build simple college admin dashboard (mock): student engagement data
- [ ] Pilot with 2 colleges: embed Raah in placement cell workflow
- [ ] Start building Raah for Colleges B2B pitch deck

---

## Phase 5 — City Scale
**Duration:** Year 1 Q3–Q4  
**Target:** 10,000 students across Gwalior + tier-2 MP cities (Indore, Bhopal, Jabalpur)  

### Distribution Strategy
- WhatsApp sharing (primary — how tier-3 India discovers apps)
- 5 college campus partnerships — Raah embedded in placement cells
- Local coaching institute partnerships
- Mouth-to-mouth: student who gets clarity shares with friend

### Infrastructure Upgrades
- Auto-scaling EC2 group (2–4 instances)
- RDS read replica for reporting queries
- CDN for static assets
- Monitoring: Grafana dashboard for key metrics

### Feature Additions
- Raah Pro launch: ₹99/month (mentor match, resume builder, mock interview AI)
- College dashboard: placement cell analytics

---

## Phase 6 — State Scale
**Duration:** Year 2  
**Target:** 500,000 students across MP + Rajasthan + UP  

### Partnership Strategy
- State government employment exchange partnerships
- NSDC (National Skill Development Corporation) formal partnership
- Open API for colleges to embed Raah directly

### Technical Upgrades
- Multi-region deployment (Mumbai + Hyderabad)
- Auto-scaling to 50,000 concurrent users
- Automated ML pipeline for opportunity feed curation
- Regional language expansion via Bhashini (Bhojpuri, Rajasthani dialects)

### Revenue at This Stage
- 10,000 Pro subscribers @ ₹799/year = ₹80L
- 100 college partnerships @ ₹1L avg = ₹1 crore
- **Total Year 2 revenue: ~₹1.8 crore**

---

## Phase 7 — National Scale
**Duration:** Year 3  
**Target:** 1.4 crore users annually (every Indian turning 18)  

### Partnership Strategy
- NSDC + AICTE formal integration — embed in formal education system
- State employment exchanges — IVR voice version for non-smartphone users
- Employer partnerships: direct hiring pipeline from Raah users
- Government scheme awareness partnership: GoI pays for awareness delivery

### Technical Upgrades
- Global CDN for low-latency voice/text
- 500,000+ concurrent users
- IVR voice interface via Twilio/Asterisk
- Fully automated opportunity feed (ML-curated, human-reviewed)

### Revenue at This Stage
- 1,00,000 Pro subscribers @ ₹799/year = ₹8 crore
- 1,000 college partnerships + Govt contract = ₹15–20 crore
- **Total Year 3 revenue: ~₹25+ crore**

---

## Phase Completion Criteria

| Phase | Done When... |
|---|---|
| Phase 0 | `GET /health` returns 200; RN app runs on Android; all API keys obtained |
| Phase 1 | 5 internal users complete full conversation + receive 3 career paths |
| Phase 2 | Full 3-layer flow works; weekly feed scheduled; Bhashini TTS integrated |
| Phase 3 | 30 real users tested; reaction videos captured; live demo ready; deployed |
| Phase 4 | 500+ real users; completion rate > 70%; A/B test concluded |
| Phase 5 | 10,000 users; 5 college partners; Raah Pro launched |
| Phase 6 | 500,000 users; NSDC partnership signed; multi-region deployed |
| Phase 7 | 1.4 crore annual users; IVR live; national govt partnership signed |

---

*Raah | Samsung Solve for Tomorrow 2026 + AWS AI for Bharat Hackathon*  
*Team System32 | Gwalior, MP | June 2026*
