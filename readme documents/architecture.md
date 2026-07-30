# Raah — Technical Architecture Document

> **Version:** 1.0  
> **Last Updated:** July 2026  
> **Project:** Raah — Free AI-Powered Career Guidance Platform  
> **Stack Overview:** React Native + FastAPI + Claude API + Bhashini + PostgreSQL + Redis + Pinecone  

---

## Table of Contents

1. [System Architecture Overview](#1-system-architecture-overview)
2. [Full Tech Stack](#2-full-tech-stack)
3. [Folder & File Structure](#3-folder--file-structure)
4. [Module-by-Module Architecture](#4-module-by-module-architecture)
5. [Data Flow — Single User Session](#5-data-flow--single-user-session)
6. [API Integrations](#6-api-integrations)
7. [Database Schema](#7-database-schema)
8. [Security Architecture](#8-security-architecture)
9. [Deployment Architecture](#9-deployment-architecture)
10. [Scalability Plan](#10-scalability-plan)

---

## 1. System Architecture Overview

Raah is a **client-server architecture** built as a **Progressive Web App (PWA)** with a **FastAPI backend** and a **React Native mobile app**.

```
╔══════════════════════════════════════════════════════════════════╗
║                        RAAH MOBILE APP                           ║
║              (React Native — Android + iOS PWA)                  ║
╚══════════════════╦═══════════════════════════════════════════════╝
                   │ HTTPS / WebSocket (encrypted)
                   │
        ┌──────────▼──────────┐
        │    App Frontend      │
        │  (React Native)      │
        │                      │
        │  ┌────────────────┐  │
        │  │  Chat UI       │  │  ← Hinglish conversational interface
        │  │  (Hinglish)    │  │
        │  └───────┬────────┘  │
        │          │            │
        │  ┌───────▼────────┐  │
        │  │  On-Device     │  │  ← Raw conversation stored ONLY here
        │  │  Session Store │  │     during active session (encrypted)
        │  │  (Encrypted)   │  │
        │  └───────┬────────┘  │
        └──────────┼────────────┘
                   │ Anonymised context only sent to server
                   │
        ┌──────────▼──────────────────────────────────────────┐
        │                  RAAH BACKEND (FastAPI)              │
        │                                                       │
        │   ┌─────────────────┐   ┌─────────────────────────┐ │
        │   │  Conversation    │   │    Career Path Engine    │ │
        │   │  Orchestrator    │   │                         │ │
        │   │                  │   │  O*NET Ontology DB      │ │
        │   │  ┌────────────┐  │   │  NCS Salary Benchmarks  │ │
        │   │  │Claude API  │  │   │  Custom ML Skill Model  │ │
        │   │  │(Anthropic) │  │   └──────────┬──────────────┘ │
        │   │  └────────────┘  │              │                 │
        │   └────────┬─────────┘              │                 │
        │            │                         │                 │
        │   ┌────────▼─────────────────────────▼──────────────┐ │
        │   │              Gap Mapper Engine                    │ │
        │   │   User Profile ──── vs ──── Role Requirements   │ │
        │   │         ↓                         ↓              │ │
        │   │    Skill Delta       Priority Ranked Resources   │ │
        │   └──────────────────────────────────────────────────┘ │
        │                                                          │
        │   ┌───────────────────────────────────────────────────┐ │
        │   │            Opportunity Feed Engine                 │ │
        │   │                                                   │ │
        │   │  ┌────────────┐ ┌──────────┐ ┌────────────────┐  │ │
        │   │  │Internshala │ │Gov Scheme│ │  Local Company  │  │ │
        │   │  │   API      │ │Database  │ │  Job Scraper   │  │ │
        │   │  └────────────┘ └──────────┘ └────────────────┘  │ │
        │   │         ↓              ↓              ↓           │ │
        │   │      [Ranked by student profile reachability]    │ │
        │   └───────────────────────────────────────────────────┘ │
        │                                                          │
        │   ┌───────────────────────────────────────────────────┐ │
        │   │              Multilingual Layer                    │ │
        │   │        Bhashini API (GoI) — Hinglish TTS          │ │
        │   └───────────────────────────────────────────────────┘ │
        └──────────────────────────────────────────────────────────┘
                   │
        ┌──────────▼──────────┐
        │   Data Layer         │
        │                      │
        │  PostgreSQL           │  ← Anonymised user profiles, career paths
        │  Redis Cache          │  ← Live opportunity feed (7-day TTL)
        │  Vector DB            │  ← Career path embeddings for semantic match
        │  (Pinecone/Qdrant)    │
        └──────────────────────┘
```

---

## 2. Full Tech Stack

### Frontend

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| Mobile App | **React Native** | 0.74+ | Single codebase for Android + iOS |
| Navigation | **React Navigation** | v6 | Stack + Tab navigation |
| State Management | **Zustand** | v4 | Lightweight global state |
| UI Components | **NativeBase** or custom | — | Component library |
| Chat UI | **react-native-gifted-chat** | latest | Conversation rendering |
| Local Storage | **MMKV** | v2 | Fast encrypted on-device session storage |
| Push Notifications | **@react-native-firebase/messaging** | v18 | Weekly accountability check-ins |
| HTTP Client | **Axios** | v1.6 | API calls to FastAPI backend |
| WebSocket | **socket.io-client** | v4 | Real-time conversation streaming |
| Analytics | **Mixpanel** (privacy-first config) | — | Session completion, drop-off tracking |

### Backend

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| API Framework | **FastAPI** (Python) | 0.110+ | High-performance async API server |
| ASGI Server | **Uvicorn** | — | Production ASGI runner |
| Process Manager | **Gunicorn** | — | Multi-worker production server |
| Task Queue | **Celery + Redis** | — | Async opportunity feed updates |
| ORM | **SQLAlchemy** | v2 | Database models and queries |
| Migrations | **Alembic** | — | Database schema migrations |
| API Docs | **Swagger UI** (built into FastAPI) | — | Auto-generated API documentation |
| Testing | **Pytest** + **HTTPX** | — | Unit + integration tests |
| Linting | **Ruff** | — | Fast Python linting |

### AI / ML

| Layer | Technology | Purpose |
|---|---|---|
| Conversational AI | **Claude API (Anthropic)** — claude-3-5-sonnet | Core conversation engine |
| Model Version | claude-3-5-sonnet-20241022 | Long-context, instruction-following |
| Career Ontology | **O*NET Web Services API** (free) | Role definitions, task lists, skill requirements |
| Indian Salary Data | **NCS Portal scraper** | India-specific salary benchmarks |
| Skill Gap ML | **Custom PyTorch model** | User profile vs. role requirements matching |
| Embeddings | **sentence-transformers** (all-MiniLM-L6-v2) | Career path semantic search |
| Vector DB | **Pinecone** (or Qdrant self-hosted) | Semantic career path matching |

### Language & Speech

| Layer | Technology | Purpose |
|---|---|---|
| Multilingual TTS | **Bhashini API (GoI)** | Free government TTS for Hinglish + 22 languages |
| Translation | **Bhashini API (GoI)** | Hindi ↔ English + regional languages |
| Language Detection | **langdetect** (Python) | Auto-detect user's preferred language from input |

### Data & Storage

| Layer | Technology | Purpose |
|---|---|---|
| Primary Database | **PostgreSQL 16** | User profiles (anonymised), career paths, sessions |
| Cache | **Redis 7** | Live opportunity feed (7-day TTL), session speed |
| Vector Search | **Pinecone** / **Qdrant** | Semantic career path matching |
| File Storage | **AWS S3** | Static assets, career path PDFs |
| Opportunity Feed | **Internshala API** + Gov DB + Scraper | Live internship and opportunity data |

### Infrastructure & DevOps

| Layer | Technology | Purpose |
|---|---|---|
| Cloud Provider | **AWS** (Mumbai region — ap-south-1) | Primary cloud |
| Compute | **AWS EC2** (t3.medium → t3.large) | FastAPI backend servers |
| Database | **AWS RDS PostgreSQL** | Managed database |
| Cache | **AWS ElastiCache Redis** | Managed Redis |
| CDN | **AWS CloudFront** | Static assets + global latency |
| Notifications | **Firebase Cloud Messaging (FCM)** | Weekly accountability push notifications |
| Containerisation | **Docker + Docker Compose** | Dev + production parity |
| CI/CD | **GitHub Actions** | Automated test + deploy pipeline |
| Monitoring | **Sentry** (error tracking) + **Prometheus + Grafana** | Application monitoring |
| Logging | **AWS CloudWatch** | Centralised log management |
| DNS | **AWS Route 53** | Domain management |

---

## 3. Folder & File Structure

### Frontend (React Native)

```
raah-app/
├── src/
│   ├── api/                          # All API calls to backend
│   │   ├── conversation.ts           # Conversation API (send message, get response)
│   │   ├── opportunities.ts          # Opportunity feed API
│   │   ├── careerPaths.ts            # Career path retrieval
│   │   ├── gapMapper.ts              # Skill gap API
│   │   └── auth.ts                   # Optional user auth (if they choose to save)
│   │
│   ├── components/                   # Reusable UI components
│   │   ├── chat/
│   │   │   ├── ChatBubble.tsx        # Individual message bubble (user + AI)
│   │   │   ├── ChatInput.tsx         # Text input with send button + mic
│   │   │   ├── TypingIndicator.tsx   # AI "thinking" animation
│   │   │   └── VoiceOutputBtn.tsx    # Trigger Bhashini TTS for any message
│   │   ├── opportunity/
│   │   │   ├── OpportunityCard.tsx   # Single opportunity display card
│   │   │   ├── OpportunityFeed.tsx   # Full scrollable feed
│   │   │   └── CategoryFilter.tsx    # Filter by internship / govt / local
│   │   ├── careerPath/
│   │   │   ├── PathCard.tsx          # Single career path display
│   │   │   ├── PathRanking.tsx       # Top 3 paths display
│   │   │   ├── TradeoffList.tsx      # Honest tradeoffs component
│   │   │   └── FirstStepCard.tsx     # "Your first step this week" card
│   │   ├── gapMapper/
│   │   │   ├── SkillGapList.tsx      # Ranked skill gaps
│   │   │   ├── ResourceCard.tsx      # Single learning resource card
│   │   │   └── ProgressBar.tsx       # Skill closure progress indicator
│   │   └── shared/
│   │       ├── Button.tsx            # Primary / secondary / ghost button
│   │       ├── Badge.tsx             # Hinglish / Remote / Free badges
│   │       ├── LoadingSpinner.tsx    # Loading state
│   │       └── ErrorBoundary.tsx     # Graceful error display
│   │
│   ├── screens/                      # Full application screens
│   │   ├── OnboardingScreen.tsx      # 3 questions: age, city, language
│   │   ├── ConversationScreen.tsx    # Main chat interface
│   │   ├── CareerPathScreen.tsx      # 3 ranked career paths output
│   │   ├── GapMapperScreen.tsx       # Skill gap analysis view
│   │   ├── OpportunityFeedScreen.tsx # Weekly opportunity feed
│   │   ├── ProfileScreen.tsx         # User's saved paths + progress
│   │   └── SettingsScreen.tsx        # Language, notifications, data deletion
│   │
│   ├── store/                        # Zustand global state
│   │   ├── conversationStore.ts      # Current conversation state
│   │   ├── userProfileStore.ts       # 15-dimension profile (in-memory)
│   │   ├── opportunityStore.ts       # Cached opportunity feed
│   │   └── sessionStore.ts           # On-device encrypted session
│   │
│   ├── hooks/                        # Custom React hooks
│   │   ├── useConversation.ts        # Conversation send/receive logic
│   │   ├── useOpportunities.ts       # Feed fetching + caching
│   │   ├── useBhashiniTTS.ts         # Voice output integration
│   │   └── useNotifications.ts       # FCM push notification setup
│   │
│   ├── utils/                        # Utility functions
│   │   ├── hinglishDetector.ts       # Detect Hinglish vs Hindi vs English
│   │   ├── profileBuilder.ts         # Build user profile from conversation
│   │   ├── sessionEncryption.ts      # On-device MMKV encryption helpers
│   │   └── formatters.ts             # Salary formatting, date display, etc.
│   │
│   ├── constants/                    # App-wide constants
│   │   ├── colors.ts                 # Design system colors
│   │   ├── fonts.ts                  # Typography definitions
│   │   ├── dimensions.ts             # Spacing, border-radius etc.
│   │   └── apiEndpoints.ts           # All backend API URLs
│   │
│   ├── navigation/                   # React Navigation setup
│   │   ├── AppNavigator.tsx          # Root navigator
│   │   ├── OnboardingNavigator.tsx   # Pre-conversation flow
│   │   └── MainTabNavigator.tsx      # Chat / Feed / Profile tabs
│   │
│   └── types/                        # TypeScript type definitions
│       ├── conversation.types.ts     # Message, conversation, profile types
│       ├── career.types.ts           # CareerPath, SkillGap, Resource types
│       └── opportunity.types.ts      # Opportunity, Category, Feed types
│
├── android/                          # Android native code
├── ios/                              # iOS native code
├── __tests__/                        # Jest test files
├── .env.example                      # Environment variable template
├── package.json
├── tsconfig.json
├── babel.config.js
└── metro.config.js
```

### Backend (FastAPI)

```
raah-backend/
├── app/
│   ├── main.py                       # FastAPI app entry point, middleware, CORS
│   │
│   ├── api/                          # API route handlers
│   │   ├── v1/
│   │   │   ├── conversation.py       # POST /conversation/message
│   │   │   ├── career_paths.py       # GET /career/paths
│   │   │   ├── gap_mapper.py         # POST /gap/analyse
│   │   │   ├── opportunities.py      # GET /opportunities/feed
│   │   │   └── health.py             # GET /health (monitoring)
│   │   └── deps.py                   # FastAPI dependency injection
│   │
│   ├── core/                         # Core business logic
│   │   ├── conversation/
│   │   │   ├── orchestrator.py       # Conversation state machine
│   │   │   ├── claude_client.py      # Claude API wrapper
│   │   │   ├── prompt_builder.py     # System prompt + context builder
│   │   │   ├── profile_extractor.py  # Extract 15 dimensions from conversation
│   │   │   └── contradiction_detector.py  # Detect + flag contradictions
│   │   ├── career/
│   │   │   ├── path_engine.py        # Career path matching logic
│   │   │   ├── onet_client.py        # O*NET API integration
│   │   │   ├── ncs_scraper.py        # NCS portal salary data scraper
│   │   │   └── path_ranker.py        # Rank paths by user profile fit
│   │   ├── gap_mapper/
│   │   │   ├── skill_analyzer.py     # Compute skill delta
│   │   │   ├── resource_ranker.py    # Rank resources by impact/hour
│   │   │   └── ml_model.py           # PyTorch skill gap model
│   │   └── opportunities/
│   │       ├── feed_engine.py        # Aggregate + rank opportunity feed
│   │       ├── internshala_client.py # Internshala API integration
│   │       ├── gov_scheme_db.py      # Government scheme database queries
│   │       └── local_scraper.py      # Local company job scraper
│   │
│   ├── models/                       # SQLAlchemy database models
│   │   ├── user.py                   # AnonymisedUser model
│   │   ├── session.py                # ConversationSession model
│   │   ├── career_path.py            # CareerPath model
│   │   └── opportunity.py            # Opportunity model
│   │
│   ├── schemas/                      # Pydantic request/response schemas
│   │   ├── conversation.py           # MessageRequest, MessageResponse
│   │   ├── career.py                 # CareerPathResponse, TradeoffSchema
│   │   ├── gap.py                    # GapAnalysisRequest, ResourceResponse
│   │   └── opportunity.py            # OpportunityResponse, FeedResponse
│   │
│   ├── db/                           # Database setup
│   │   ├── database.py               # SQLAlchemy engine + session factory
│   │   └── init_db.py                # Database initialisation script
│   │
│   ├── cache/                        # Redis caching layer
│   │   ├── redis_client.py           # Redis connection + helpers
│   │   └── feed_cache.py             # Opportunity feed cache (7-day TTL)
│   │
│   ├── ml/                           # Machine learning models
│   │   ├── skill_gap_model/
│   │   │   ├── model.py              # PyTorch model definition
│   │   │   ├── train.py              # Training script
│   │   │   ├── inference.py          # Inference wrapper
│   │   │   └── weights/              # Trained model weights
│   │   └── embeddings/
│   │       ├── career_embedder.py    # sentence-transformers wrapper
│   │       └── pinecone_client.py    # Pinecone vector DB client
│   │
│   ├── tasks/                        # Celery async tasks
│   │   ├── feed_updater.py           # Weekly opportunity feed refresh
│   │   ├── ncs_updater.py            # Quarterly NCS salary data update
│   │   └── notification_sender.py   # FCM weekly check-in notifications
│   │
│   ├── config/                       # Configuration
│   │   ├── settings.py               # Pydantic Settings (env vars)
│   │   └── logging.py                # Logging configuration
│   │
│   └── utils/                        # Utility functions
│       ├── bhashini_client.py        # Bhashini API TTS + translation
│       ├── anonymiser.py             # PII stripping before storage
│       └── validators.py             # Input validation helpers
│
├── alembic/                          # Database migrations
│   ├── versions/                     # Migration files
│   └── alembic.ini
│
├── tests/                            # Pytest test suite
│   ├── unit/
│   │   ├── test_conversation.py
│   │   ├── test_gap_mapper.py
│   │   └── test_opportunity_feed.py
│   └── integration/
│       ├── test_api_endpoints.py
│       └── test_claude_integration.py
│
├── data/                             # Static data files
│   ├── onet_careers.json             # Cached O*NET career data
│   ├── gov_schemes.json              # Government scheme database
│   ├── hinglish_prompts.json         # Conversation prompt templates
│   └── confusion_archetypes.json     # 10 user confusion archetypes
│
├── docker-compose.yml                # Local development setup
├── Dockerfile                        # Production Docker image
├── requirements.txt                  # Python dependencies
├── .env.example                      # Environment variable template
└── pyproject.toml                    # Project metadata + tool config
```

### Infrastructure (DevOps)

```
raah-infra/
├── docker/
│   ├── Dockerfile.backend            # FastAPI production image
│   ├── Dockerfile.celery             # Celery worker image
│   └── docker-compose.dev.yml        # Full local development stack
│
├── github-actions/
│   ├── ci.yml                        # Run tests on every PR
│   ├── deploy-staging.yml            # Deploy to staging on merge to develop
│   └── deploy-prod.yml               # Deploy to production on release tag
│
├── monitoring/
│   ├── prometheus.yml                # Prometheus scrape config
│   ├── grafana-dashboard.json        # Grafana dashboard for Raah metrics
│   └── sentry.config.js              # Sentry error tracking config
│
└── scripts/
    ├── seed_db.py                    # Seed dev database with sample data
    ├── update_onet.py                # Refresh O*NET career data
    └── refresh_gov_schemes.py        # Refresh government scheme database
```

---

## 4. Module-by-Module Architecture

### 4.1 Conversation Engine Architecture

```
User sends message (Hinglish text)
         │
         ▼
[React Native Frontend]
  - Append to local MMKV session store (encrypted)
  - Send to backend: POST /api/v1/conversation/message
  - Payload: { session_id, message, anonymised_profile_state }
         │
         ▼
[FastAPI: conversation.py endpoint]
  - Validate request
  - Load conversation context (Redis cache, 24h TTL)
         │
         ▼
[Conversation Orchestrator: orchestrator.py]
  - Determine conversation stage (onboarding / exploration / constraints / synthesis)
  - Update 15-dimension profile extractor with new message
  - Detect contradictions (contradiction_detector.py)
         │
         ▼
[Prompt Builder: prompt_builder.py]
  - Build system prompt (from systemPrompt.md template)
  - Inject current profile state (anonymised)
  - Inject conversation history (last 15 exchanges)
  - Inject contradiction flags if any
  - Inject user's city + language preference
         │
         ▼
[Claude API: claude_client.py]
  - Model: claude-3-5-sonnet-20241022
  - Temperature: 0.7 (creative but consistent)
  - Max tokens: 500 (keep responses conversational, not essays)
  - Stream: True (show text as it generates)
         │
         ▼
[Bhashini API: bhashini_client.py] (if voice output requested)
  - Translate/TTS the Claude response
  - Return audio URL
         │
         ▼
[Response returned to frontend]
  - AI message text (Hinglish)
  - Optional: audio URL for voice output
  - conversation_stage (to know when synthesis is ready)
  - updated_profile_completeness (0–100%)
```

### 4.2 Career Path Engine Architecture

```
[Conversation Orchestrator] triggers synthesis when profile is ≥ 80% complete
         │
         ▼
[Profile Extractor: profile_extractor.py]
  - Produces structured 15-dimension user profile object
  - {family_veto: HIGH, financial_timeline: 6_months, mobility: NO_RELOCATION,
     english_confidence: BASIC, risk_appetite: LOW, ... }
         │
         ▼
[Career Path Engine: path_engine.py]
  - Query Pinecone vector DB with profile embedding
  - Retrieve top 20 semantically similar career paths
  - Filter by: mobility constraint, financial timeline, digital access, English requirement
         │
         ▼
[O*NET Client: onet_client.py]
  - Fetch role definitions, task lists, required skills for each candidate path
         │
         ▼
[NCS Scraper: ncs_scraper.py]
  - Fetch India-specific salary data for each path
  - Filter by: city tier (tier-2 vs metro), experience level (0–2 years)
         │
         ▼
[Path Ranker: path_ranker.py]
  - Score each path against the 15-dimension profile
  - Rank by fit score
  - Select top 3
  - Generate honest tradeoffs using Claude
         │
         ▼
[Response: 3 career paths with salary, fit reason, tradeoffs, #1 gap, first step]
```

### 4.3 Opportunity Feed Architecture

```
[Celery Beat Scheduler] — runs every Sunday at 2 AM IST
         │
         ▼
[Feed Engine: feed_engine.py]
  │
  ├──▶ [Internshala Client: internshala_client.py]
  │     - Fetch all remote internships added in last 7 days
  │     - Filter: remote-eligible, stipend > ₹3,000, open to freshers
  │
  ├──▶ [Gov Scheme DB: gov_scheme_db.py]
  │     - Query local JSON database of government schemes
  │     - Filter by: age eligibility, income bracket, enrollment status
  │
  └──▶ [Local Scraper: local_scraper.py]
        - Scrape local job listings for target cities (Gwalior, Indore, Bhopal, Jabalpur)
        - Sources: local newspaper job sections, city-specific job groups
         │
         ▼
[Feed Ranker]
  - Score each opportunity against user profile:
    * City match (local >> remote >> relocation required)
    * Skill match (gap mapper output used as filter)
    * Timeline match (quick income vs. long-term)
    * Eligibility match (age, education, income)
         │
         ▼
[Redis Cache: feed_cache.py]
  - Store ranked feed per user segment (7-day TTL)
  - Invalidate on weekly refresh
         │
         ▼
[Firebase Cloud Messaging: notification_sender.py]
  - Push weekly notification: "Raah ne tumhare liye 5 nayi opportunities dhundhli hain!"
  - Deep link to opportunity feed screen
```

---

## 5. Data Flow — Single User Session

```
User opens app (first time)
      │
      ▼
OnboardingScreen: 3 questions (age, city, language) — 30 seconds
  - Stored in MMKV (on-device) + sent to backend as anonymised_context
      │
      ▼
ConversationScreen: AI Conversation begins
  - Frontend: user types message → appended to local session store → POST to /conversation/message
  - Backend: orchestrator processes → Claude API called → response streamed back
  - Frontend: response displayed + optional TTS (Bhashini)
  - Loop: 10–15 exchanges
      │
      ▼
Conversation Complete (profile_completeness ≥ 80%)
  - Backend automatically triggers Career Path Engine
      │
      ▼
CareerPathScreen: 3 ranked career paths shown
  - User selects their preferred path (or asks for re-conversation)
  - Selection stored: MMKV (on-device) + POST to /career/select
      │
      ▼
GapMapperScreen: Skill gap analysis for chosen path
  - Backend: Gap Mapper Engine runs → resources ranked → response returned
  - Frontend: Ranked skill list + free resources displayed
      │
      ▼
OpportunityFeedScreen: Weekly personalised feed
  - Backend: Redis cache queried (or fresh fetch if expired)
  - Frontend: Feed rendered, filtered by category
      │
      ▼
Accountability Loop activated
  - FCM token registered for weekly check-in notifications
  - Re-conversation always available via bottom tab
      │
      ▼
[Every Sunday] Feed refreshed automatically
  - New opportunities pushed via FCM notification
  - User returns, feed updated
```

---

## 6. API Integrations

### Claude API (Anthropic)
- **Purpose:** Core conversational AI
- **Model:** claude-3-5-sonnet-20241022
- **Endpoint:** `https://api.anthropic.com/v1/messages`
- **Auth:** API key (stored in environment variable `ANTHROPIC_API_KEY`)
- **Rate limits:** 50 RPM on Tier 1; scale to 2,000 RPM on Tier 2
- **Cost:** ~$3 per 1M input tokens; ~$15 per 1M output tokens
- **Fallback:** If API unavailable → serve cached conversation flow templates

### Bhashini API (Government of India)
- **Purpose:** Hinglish TTS + multilingual translation
- **Endpoint:** `https://dhruva-api.bhashini.gov.in/services/inference/pipeline`
- **Auth:** API key from Bhashini registration (free for government-approved use cases)
- **Services used:** ASR (speech to text), NMT (translation), TTS (text to speech)
- **Languages:** Hindi, Hinglish, 22 Indian languages planned for Year 2
- **Cost:** Free for verified social impact use cases

### Internshala API
- **Purpose:** Live remote internship listings
- **Endpoint:** Internshala Partner API (apply for access)
- **Data fetched:** Title, company, stipend, duration, skills required, city, remote flag
- **Refresh:** Every 7 days via Celery task
- **Fallback:** Cached data from previous week if API unavailable

### O*NET Web Services API
- **Purpose:** Career role definitions, task lists, skill requirements
- **Endpoint:** `https://services.onetcenter.org/ws/`
- **Auth:** Free API key from O*NET (open government dataset)
- **Data fetched:** Occupation titles, descriptions, required skills, work activities
- **Refresh:** Quarterly (career definitions don't change frequently)

### NCS Portal (National Career Service)
- **Purpose:** India-specific salary benchmarks by role, city, experience
- **Access:** Web scraping (no official API available)
- **Scraper:** Python + BeautifulSoup + rotating proxies
- **Refresh:** Quarterly
- **Storage:** PostgreSQL table `salary_benchmarks`

### Firebase Cloud Messaging (FCM)
- **Purpose:** Weekly accountability push notifications
- **SDK:** Firebase Admin SDK (Python) on backend; `@react-native-firebase/messaging` on frontend
- **Notification types:**
  - Weekly feed refresh: *"Raah ne tumhare liye 5 nayi opportunities dhundhli hain!"*
  - Milestone: *"Tune SQL course complete kiya! Agle step pe chalo."*
  - Re-conversation prompt: *"1 mahine ho gaya — situation change hui? Let's re-assess."*

---

## 7. Database Schema

### PostgreSQL Tables

```sql
-- Anonymised user (no PII stored without consent)
CREATE TABLE anonymised_users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_token VARCHAR(64) UNIQUE NOT NULL,  -- random, not linked to device ID
    age_bracket VARCHAR(10),                     -- '16-18', '19-22', '22-24'
    city_tier VARCHAR(10),                       -- 'tier2', 'tier3'
    city_name VARCHAR(100),                      -- Gwalior, Indore etc.
    language_preference VARCHAR(20),             -- 'hinglish', 'hindi', 'english'
    created_at TIMESTAMP DEFAULT NOW(),
    last_active TIMESTAMP DEFAULT NOW(),
    fcm_token VARCHAR(256),                      -- For push notifications
    pro_subscriber BOOLEAN DEFAULT FALSE
);

-- Career paths selected by user
CREATE TABLE user_career_paths (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES anonymised_users(id),
    path_rank INTEGER,                            -- 1, 2, or 3
    role_title VARCHAR(200),
    onet_code VARCHAR(20),
    salary_min INTEGER,                           -- In rupees per annum
    salary_max INTEGER,
    fit_score FLOAT,                              -- 0.0 - 1.0
    selected BOOLEAN DEFAULT FALSE,               -- Did user choose this path?
    created_at TIMESTAMP DEFAULT NOW()
);

-- Skill gaps per selected path
CREATE TABLE skill_gaps (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES anonymised_users(id),
    path_id UUID REFERENCES user_career_paths(id),
    skill_name VARCHAR(200),
    priority_rank INTEGER,                        -- 1 = most important
    resource_url TEXT,
    resource_name VARCHAR(200),
    resource_cost VARCHAR(50),                    -- 'Free', '₹999', etc.
    estimated_hours INTEGER,
    completed BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Opportunity feed items
CREATE TABLE opportunities (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source VARCHAR(50),                           -- 'internshala', 'govt_scheme', 'local', 'competition'
    title VARCHAR(300),
    company_or_org VARCHAR(200),
    stipend_min INTEGER,
    stipend_max INTEGER,
    duration VARCHAR(100),
    skills_required TEXT[],
    city VARCHAR(100),
    is_remote BOOLEAN DEFAULT FALSE,
    application_url TEXT,
    deadline DATE,
    eligible_age_min INTEGER,
    eligible_age_max INTEGER,
    fetched_at TIMESTAMP DEFAULT NOW(),
    expires_at TIMESTAMP
);

-- Salary benchmarks (scraped from NCS portal)
CREATE TABLE salary_benchmarks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    role_title VARCHAR(200),
    onet_code VARCHAR(20),
    city_tier VARCHAR(10),                        -- 'tier2', 'metro'
    experience_years_min INTEGER,
    experience_years_max INTEGER,
    salary_min INTEGER,
    salary_max INTEGER,
    salary_median INTEGER,
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Government scheme database
CREATE TABLE govt_schemes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scheme_name VARCHAR(300),
    ministry VARCHAR(200),
    benefit_description TEXT,
    benefit_amount VARCHAR(100),
    age_min INTEGER,
    age_max INTEGER,
    income_ceiling INTEGER,                       -- Annual family income in rupees
    education_requirement VARCHAR(200),
    application_url TEXT,
    deadline DATE,
    is_active BOOLEAN DEFAULT TRUE,
    updated_at TIMESTAMP DEFAULT NOW()
);
```

### Redis Keys

```
# Opportunity feed cache (per user segment)
raah:feed:{city_tier}:{age_bracket}:{career_path_slug}  → JSON array, TTL 7 days

# Active conversation context
raah:conv:{session_id}  → {messages: [...], profile_state: {...}}, TTL 24 hours

# Career path embeddings lookup
raah:path:{onet_code}  → embedding vector, TTL 30 days
```

---

## 8. Security Architecture

### On-Device Data
- All raw conversation content stored in **MMKV encrypted storage** on the device
- MMKV uses AES-256 encryption with device-specific key
- Session cleared when user explicitly ends conversation or after 48 hours of inactivity

### Server-Side
- All API endpoints served over **HTTPS/TLS 1.3**
- No raw conversation text stored on server
- Only anonymised profile signals (dimension values, not raw text) stored in PostgreSQL
- Session tokens are random UUIDs — not linked to device ID, phone number, or email
- API keys stored in **AWS Secrets Manager** — never in code or `.env` files in production

### API Security
- Rate limiting: 60 requests/minute per session token (via FastAPI middleware)
- Request validation: Pydantic schemas on every endpoint
- CORS: Configured to only allow requests from official Raah app origins
- SQL injection: Prevented by SQLAlchemy ORM (no raw SQL queries)

### Data Retention
- Anonymised user profiles: retained for 2 years (for model improvement)
- Raw conversation content: NEVER stored on server
- On-device session data: cleared after 48 hours of inactivity
- User can delete all their data at any time via Settings → Delete My Data

---

## 9. Deployment Architecture

### Development Environment
```bash
# Start full local stack
docker-compose -f docker/docker-compose.dev.yml up

# Services started:
# - FastAPI backend: localhost:8000
# - PostgreSQL: localhost:5432
# - Redis: localhost:6379
# - Celery worker: (background)
# - Celery Beat (scheduler): (background)
```

### Staging Environment
- **URL:** staging.raah.app
- **Trigger:** Merge to `develop` branch → GitHub Actions → deploy to staging EC2
- **Database:** Separate RDS instance with synthetic data

### Production Environment
- **URL:** raah.app
- **Trigger:** Release tag (`v1.x.x`) → GitHub Actions → deploy to production
- **Instances:** 2x EC2 t3.medium behind ALB (Application Load Balancer)
- **Database:** RDS PostgreSQL Multi-AZ (automatic failover)
- **Cache:** ElastiCache Redis cluster

### Environment Variables Required
```bash
# AI APIs
ANTHROPIC_API_KEY=sk-ant-...
BHASHINI_API_KEY=...
BHASHINI_USER_ID=...

# External APIs
ONET_API_KEY=...
INTERNSHALA_API_KEY=...

# Database
DATABASE_URL=postgresql://user:pass@host:5432/raah_db

# Cache
REDIS_URL=redis://localhost:6379

# Vector DB
PINECONE_API_KEY=...
PINECONE_ENVIRONMENT=...

# Notifications
FIREBASE_SERVICE_ACCOUNT_JSON=...

# Storage
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_S3_BUCKET_NAME=raah-assets

# App Config
ENVIRONMENT=production  # or staging, development
SECRET_KEY=...  # For session signing
ALLOWED_ORIGINS=https://raah.app
```

---

## 10. Scalability Plan

### Year 1 — 10,000 Users
- **Infrastructure:** Single EC2 t3.medium + RDS db.t3.micro + ElastiCache cache.t2.micro
- **Region:** AWS Mumbai (ap-south-1)
- **Concurrent users:** 1,000
- **Cost estimate:** ~₹15,000–25,000/month

### Year 2 — 500,000 Users
- **Infrastructure:** Auto-scaling EC2 group (4–16 instances) + RDS Multi-AZ + ElastiCache cluster
- **Concurrent users:** 50,000
- **Additional:** Read replicas for PostgreSQL; Pinecone scale tier
- **Cost estimate:** ~₹3–5 lakh/month

### Year 3 — 1.4 Crore Users Annually
- **Infrastructure:** Multi-region (Mumbai + Hyderabad) + Global CDN + Kubernetes
- **Concurrent users:** 500,000+
- **Additional:** Dedicated ML inference servers; real-time job market intelligence pipeline
- **IVR infrastructure:** Asterisk + Twilio for voice call handling
- **Cost estimate:** ~₹20–40 lakh/month (covered by B2B revenue by this point)

---

*Raah | Samsung Solve for Tomorrow 2026 + AWS AI for Bharat Hackathon*  
*Team System32 | Gwalior, MP | June 2026*
