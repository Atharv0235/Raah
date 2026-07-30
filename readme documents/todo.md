# Raah — Todo & Current Sprint

> **Last Updated:** July 2026  
> **Current Phase:** Phase 0 → Phase 1 Transition  
> **Current Sprint:** Foundation Setup + Conversation Engine  
> **Sprint Duration:** Week 1 → Week 5  

---

## 🔥 Right Now — Active Tasks (This Week)

### Foundation Setup (Phase 0)
- [ ] Create GitHub repos: `raah-app`, `raah-backend`, `raah-infra`
- [ ] Set up Docker Compose: FastAPI + PostgreSQL + Redis locally
- [ ] Get O*NET API key → https://services.onetcenter.org/developer/
- [ ] Apply for Bhashini API key → https://bhashini.gov.in/ulca/sign-up
- [ ] Apply for Internshala Partner API access → email partner@internshala.com
- [ ] Create AWS account, launch RDS PostgreSQL (db.t3.micro) + ElastiCache Redis
- [ ] Create `.env.example` with all required environment variables
- [ ] Write `GET /health` FastAPI endpoint — must return 200 OK
- [ ] Initialize React Native project with TypeScript strict mode
- [ ] Set up `react-native-mmkv` encrypted local storage

---

## 📋 Up Next — This Sprint

### Phase 1: AI Conversation Engine (Weeks 2–5)

#### Week 2 Targets
- [ ] Install `anthropic` Python SDK, create `claude_client.py` async wrapper
- [ ] Implement conversation context management in Redis (15-message sliding window, 24h TTL)
- [ ] Write `POST /api/v1/conversation/message` endpoint with streaming
- [ ] Write `POST /api/v1/conversation/start` onboarding endpoint
- [ ] Load initial system prompt from `systemPrompt.md` → plug into `prompt_builder.py`
- [ ] Test system prompt with Ankit persona (12th fail, gaming interest, Gwalior)
- [ ] Test system prompt with Priya persona (B.Com, conservative family, no relocation)
- [ ] Test system prompt with Rohan persona (graduate, needs income fast)
- [ ] Iterate system prompt until conversation feels natural in all 3 archetypes
- [ ] Build `OnboardingScreen` in React Native (3 questions: age, city, language)
- [ ] Build `ConversationScreen` with `react-native-gifted-chat`

#### Week 3 Targets
- [ ] Build `profile_extractor.py` — extract 15-dimension profile from conversation text
- [ ] Build `contradiction_detector.py` — flag contradictions across conversation
- [ ] Implement conversation stage state machine in `orchestrator.py`
  - Stages: onboarding → exploration → constraints → synthesis
  - Auto-advance when profile_completeness reaches thresholds
- [ ] Implement streaming text display in `ConversationScreen` (words appear as generated)
- [ ] Add typing indicator animation during AI response

#### Week 4 Targets
- [ ] Integrate O*NET API — fetch career definitions, required skills, task lists
- [ ] Generate career path embeddings with `sentence-transformers`
- [ ] Set up Pinecone vector DB, store 500+ career embeddings
- [ ] Scrape NCS portal for tier-2 city salary benchmarks → store in `salary_benchmarks`
- [ ] Build `path_ranker.py` — filter by constraints, score by fit, select top 3
- [ ] Build `CareerPathScreen` — display 3 ranked paths with all metadata
- [ ] Test: does synthesis output reference what the user actually said? (not generic)

#### Week 5 Targets
- [ ] Internal test with 5 classmates — full end-to-end
- [ ] Fix all P0 bugs from internal testing
- [ ] Test on Redmi 9 / low-end Android — must feel smooth
- [ ] Verify app works on 3G connection
- [ ] Add Sentry error tracking to both frontend and backend

---

## 📅 Coming Up — Phase 2 (Month 2)

### Skill Gap Mapper
- [ ] Build `skill_analyzer.py` — compute delta: role skills required vs. user current skills
- [ ] Build `resource_ranker.py` — rank learning resources by impact/hour
- [ ] Train basic PyTorch skill gap model
- [ ] Create `POST /api/v1/gap/analyse` endpoint
- [ ] Build `GapMapperScreen` with ranked skill list + free resources

### Government Scheme Database
- [ ] Build `govt_schemes` PostgreSQL table
- [ ] Populate with PM Kaushal Vikas Yojana, Startup India Seed Fund, PM YUVA 2.0, Central Sector Scholarship, NITI Aayog AIM, MPSSDEGB schemes
- [ ] Build eligibility matcher for each scheme

### Internshala + Local Scraper
- [ ] Integrate Internshala Partner API → fetch remote internships filtered by domain
- [ ] Build local job scraper for Gwalior, Indore, Bhopal, Jabalpur, Jhansi
- [ ] Build `feed_engine.py` — aggregate all sources, rank by reachability
- [ ] Schedule Celery Beat task: Sunday 2 AM IST feed refresh
- [ ] Build `OpportunityFeedScreen` with category filter tabs

### Bhashini TTS
- [ ] Integrate Bhashini API for voice output
- [ ] Add voice output button to every conversation message
- [ ] Test Hinglish TTS quality — does it sound natural?

---

## 🔮 Future — Phase 3+ (Month 3 and beyond)

### Integration & Polish
- [ ] Connect all 3 layers: Conversation → Career Paths → Gap Mapper → Feed → Loop
- [ ] Build bottom tab navigation: Chat / Feed / My Progress
- [ ] Build `ProgressScreen` — career path + skill checklist + last 3 opportunities
- [ ] Build `SettingsScreen` — language, notifications, data deletion
- [ ] Implement FCM weekly accountability notifications
- [ ] Add "Re-start conversation" / "My situation changed" flow

### Real User Testing
- [ ] Recruit 30 real users (10 per segment) in Gwalior
- [ ] Run 30 user test sessions
- [ ] Capture reaction videos (especially "personalised path" moment)
- [ ] Post-session 5-question survey

### Demo Preparation
- [ ] Record demo video for Samsung Solve for Tomorrow submission
- [ ] Prepare live demo (judge can talk to Raah in real time)
- [ ] Build simple analytics dashboard: completions, paths selected, feed clicks
- [ ] Deploy to production: raah.app

### Raah Pro (Month 5–6)
- [ ] Build mentor match feature (connect user with professional 2-3 years ahead)
- [ ] Build AI resume builder (role-specific, tailored to tier-2 job market)
- [ ] Build mock interview AI (role-specific questions + Claude feedback)
- [ ] Set up Razorpay payment for ₹99/month subscription
- [ ] Build WhatsApp integration for check-ins and opportunities

### College B2B (Year 1 Q3)
- [ ] Build college admin dashboard (placement cell analytics)
- [ ] Build bulk student onboarding via college email
- [ ] Reach out to 10 Gwalior-area colleges
- [ ] Pilot with 2 colleges

---

## ✅ Completed

*Nothing completed yet — this is the start of the project.*

---

## 🐛 Known Issues

*None yet — project hasn't started. Issues will be logged here as they appear during development.*

Issue template:
```
BUG: [Short description]
Severity: P0 (blocker) / P1 (high) / P2 (medium) / P3 (low)
Steps to reproduce: [...]
Expected: [...]
Actual: [...]
Assigned to: [name]
```

---

## 🔑 Key Decision Log

Track important architectural and product decisions here so everyone on the team understands the reasoning.

| Date | Decision | Reason | Decided By |
|---|---|---|---|
| July 2026 | Use Claude API (Anthropic) over GPT-4 | Claude excels at long-context, nuanced conversations; better instruction-following for the 15-dimension extraction task | Team |
| July 2026 | React Native over Flutter | Larger ecosystem, more React Native developers in Gwalior job market for future hiring | Team |
| July 2026 | PWA first, then native app | Faster to market; no app store approval delays; works on any Android without download | Team |
| July 2026 | Hinglish over Hindi translation | Translated Hindi feels foreign; Hinglish is native. Language is the trust mechanism. | Team + User research |
| July 2026 | O*NET over building our own career DB | O*NET has 900+ careers with full skill requirements; building from scratch would take 12+ months | Team |
| July 2026 | FastAPI over Django | Django is too heavy for an API-only backend; FastAPI's async support is critical for streaming Claude responses | Team |
| July 2026 | No email registration for core features | Every registration step loses 30-40% of users. Conversation IS the onboarding. | Team + User research |
| July 2026 | Store conversation data on-device only | Privacy is the trust prerequisite for honest conversations. Without trust, users give fake answers. | Team |

---

## 📞 Key Contacts & Resources

| Resource | Link / Contact |
|---|---|
| O*NET API Documentation | https://services.onetcenter.org/developer/ |
| Bhashini API | https://bhashini.gov.in/ulca |
| Claude API Docs | https://docs.anthropic.com |
| Internshala Partner API | partner@internshala.com |
| NCS Portal | https://www.ncs.gov.in |
| PM Kaushal Vikas Yojana | https://pmkvyofficial.org |
| Startup India Seed Fund | https://seedfund.startupindia.gov.in |
| iCall Mental Health Helpline | 9152987821 (referenced in system prompt for crisis response) |

---

## 📊 Current Metrics (Updated Weekly)

| Metric | Target | Current |
|---|---|---|
| Conversation completion rate | > 70% | — (not launched) |
| Average session length | 8–15 min | — |
| Opportunity feed CTR | > 25% | — |
| NPS Score | > 50 | — |
| Total users | 10,000 (Year 1) | 0 |

---

*Raah | Team System32 | Gwalior, MP | June 2026*  
*Update this file every Monday morning before standup.*
