# Raah — Rules & Coding Standards

> **Version:** 1.0  
> **Last Updated:** July 2026  
> **Purpose:** Define what to use, what to avoid, coding conventions, AI boundaries, error handling, and privacy rules for the Raah codebase. Every developer and every AI coding assistant working on this project MUST follow these rules.

---

## Table of Contents

1. [Non-Negotiable Rules](#1-non-negotiable-rules)
2. [What to Use — Approved Libraries & Tools](#2-what-to-use--approved-libraries--tools)
3. [What to Avoid — Banned Libraries & Patterns](#3-what-to-avoid--banned-libraries--patterns)
4. [AI Coding Boundaries (for AI Assistants)](#4-ai-coding-boundaries-for-ai-assistants)
5. [Privacy Rules — Absolute Constraints](#5-privacy-rules--absolute-constraints)
6. [Error Handling Standards](#6-error-handling-standards)
7. [API Design Standards](#7-api-design-standards)
8. [Frontend Coding Standards](#8-frontend-coding-standards)
9. [Backend Coding Standards](#9-backend-coding-standards)
10. [Database Rules](#10-database-rules)
11. [Testing Requirements](#11-testing-requirements)
12. [Git Workflow](#12-git-workflow)
13. [Performance Rules](#13-performance-rules)
14. [Security Rules](#14-security-rules)

---

## 1. Non-Negotiable Rules

These rules cannot be overridden, ever, by anyone, for any reason:

### 🔴 RULE 1 — No Raw Conversation Data on Server
**THE MOST IMPORTANT RULE.** Raw conversation text between the user and the AI is NEVER stored on the backend server. Only anonymised extracted signals (dimension values) may be stored.

```python
# ❌ FORBIDDEN — NEVER DO THIS
db.save_message(user_id=user_id, content=raw_message_text)

# ✅ CORRECT — Extract signal, store only the dimension value
profile_update = extractor.extract_dimension(message_text)
db.update_profile(session_id=session_id, dimension=profile_update)
```

### 🔴 RULE 2 — No PII Without Explicit Consent
Personal Identifiable Information (name, phone number, email, Aadhaar, location beyond city-level) must NEVER be collected, stored, or transmitted without an explicit opt-in action from the user.

### 🔴 RULE 3 — API Keys Never in Code
API keys, secrets, and credentials must NEVER appear in source code, git commits, or `.env` files committed to version control. Use AWS Secrets Manager in production and `.env` (git-ignored) in development.

### 🔴 RULE 4 — The Student Never Pays for Core Features
No code, no UI, no API should ever gate the AI conversation, gap analysis, or opportunity feed behind a payment wall or subscription. These are permanently free.

### 🔴 RULE 5 — Hinglish First
Every user-facing string in the app must be available in Hinglish. English-only strings are not acceptable for any user-facing content.

---

## 2. What to Use — Approved Libraries & Tools

### Frontend (React Native)

| Category | Use This | Reason |
|---|---|---|
| Navigation | `react-navigation` v6 | Industry standard, well-maintained |
| State | `zustand` | Lightweight, no boilerplate, perfect for our scale |
| HTTP | `axios` | Interceptors for auth + error handling |
| Local Storage | `react-native-mmkv` | 10x faster than AsyncStorage + built-in encryption |
| Chat UI | `react-native-gifted-chat` | Purpose-built for conversation UI |
| Push Notifications | `@react-native-firebase/messaging` | Only FCM provider |
| Forms | `react-hook-form` | Minimal re-renders, built-in validation |
| Icons | `react-native-vector-icons` | Comprehensive icon set |
| Animations | `react-native-reanimated` v3 | Smooth 60fps animations on UI thread |
| Testing | `jest` + `@testing-library/react-native` | Standard for RN testing |
| Type checking | TypeScript (strict mode) | Required on all files |

### Backend (Python)

| Category | Use This | Reason |
|---|---|---|
| API Framework | `fastapi` | Async, fast, auto-docs |
| ASGI Server | `uvicorn[standard]` | Production-grade ASGI |
| ORM | `sqlalchemy` v2 with async | Type-safe, async support |
| Migrations | `alembic` | Pairs perfectly with SQLAlchemy |
| Validation | `pydantic` v2 | FastAPI's native schema library |
| HTTP Client | `httpx` (async) | Async HTTP calls to external APIs |
| Task Queue | `celery` + `redis` | For weekly feed refresh jobs |
| AI Client | `anthropic` (official SDK) | Official Python SDK for Claude |
| ML | `torch` + `transformers` | PyTorch for skill gap model |
| Embeddings | `sentence-transformers` | Career path semantic search |
| Testing | `pytest` + `pytest-asyncio` + `httpx` | Async-compatible test suite |
| Linting | `ruff` | Fastest Python linter |
| Formatting | `black` | Consistent formatting |
| Type checking | `mypy` | Static type checking |

### Infrastructure

| Category | Use This | Reason |
|---|---|---|
| Cloud | AWS (Mumbai region) | Lowest latency for Indian users |
| Database | PostgreSQL 16 (RDS) | Reliable, JSONB support, free tier available |
| Cache | Redis 7 (ElastiCache) | Session caching + opportunity feed |
| Vector DB | Pinecone (Starter tier first) | Managed, no infrastructure needed |
| Containers | Docker + Docker Compose | Dev/prod parity |
| CI/CD | GitHub Actions | Free for open source, integrates with repo |
| Monitoring | Sentry (errors) + Prometheus/Grafana (metrics) | Industry standard |
| Secrets | AWS Secrets Manager | Never .env in production |

---

## 3. What to Avoid — Banned Libraries & Patterns

### Frontend — DO NOT USE

| Avoid | Instead Use | Reason |
|---|---|---|
| `redux` / `redux-toolkit` | `zustand` | Massive overkill for this app's state needs |
| `react-native-async-storage` | `react-native-mmkv` | 10x slower, no encryption |
| `moment.js` | `date-fns` or native `Intl` | moment is deprecated + huge bundle size |
| `lodash` (full import) | Native JS methods or specific imports | `import _ from 'lodash'` adds 70kb |
| `react-native-elements` | Custom components or NativeBase | Inconsistent theming for our brand |
| Class components | Functional components + hooks | No new class components ever |
| `any` TypeScript type | Specific types or `unknown` | Defeats purpose of TypeScript |
| Inline styles | StyleSheet.create() | Performance + maintainability |
| `console.log` in production | Conditional logging utility | Security + performance |
| Direct screen-to-screen data passing (props drilling) | Zustand store | Unmaintainable at scale |

### Backend — DO NOT USE

| Avoid | Instead Use | Reason |
|---|---|---|
| `flask` | `fastapi` | Flask is synchronous; we need async for Claude API streaming |
| `django` | `fastapi` | Way too heavy for an API-only backend |
| Raw SQL strings | SQLAlchemy ORM | SQL injection risk + unreadable |
| `requests` library | `httpx` (async) | `requests` is synchronous; will block the event loop |
| Storing API keys in code | AWS Secrets Manager / environment variables | Critical security issue |
| `print()` for logging | Python `logging` module | No structured logging capability |
| God functions (>50 lines) | Decompose into small focused functions | Unmaintainable |
| Global mutable state | Dependency injection via FastAPI deps | Thread-unsafe in async context |
| Ignoring exceptions with bare `except:` | Catch specific exceptions | Hides bugs |
| Synchronous calls to Claude API | Async with `await` | Will block entire server under load |

### Architectural Patterns — NEVER DO

| Pattern | Why It's Banned |
|---|---|
| Store raw conversation text in database | Privacy rule violation — user trust destroyed |
| Collect user's name, phone, or Aadhaar | PII violation — not needed for the product |
| Make Claude API calls from frontend | API key would be exposed; security breach |
| Hard-code any career data | All career data must come from O*NET + NCS (live) |
| Skip error boundaries on conversation screen | If conversation crashes, user loses their entire session |
| Recommend careers without checking constraints | Generic advice is the problem we're solving — never give it |
| Show English-only error messages | User is Hinglish-first; English errors break trust |
| Store FCM tokens in local storage only | If device is reset, user loses notifications — store in DB too |

---

## 4. AI Coding Boundaries (for AI Assistants)

These rules define what AI coding assistants (Claude, Cursor, GitHub Copilot) working on this codebase are and are NOT allowed to do.

### ✅ AI May Do
- Generate boilerplate code for defined patterns (API endpoints, models, screens)
- Write unit tests for existing functions
- Refactor code to match the patterns defined in this file
- Generate TypeScript types from schema definitions
- Write SQL migrations based on schema changes in `models/`
- Implement UI components based on the design system in `constants/`
- Translate English strings to Hinglish equivalents for UI

### ❌ AI Must NOT Do

**Privacy boundaries:**
- Add any code that stores raw conversation text in a database
- Add any user tracking, analytics beyond what's defined in this file
- Modify the anonymisation logic in `anonymiser.py`
- Add new PII fields to any database model

**Architecture boundaries:**
- Change the tech stack (no adding Django, Flask, Redux, etc.)
- Move Claude API calls to the frontend
- Remove error boundaries from conversation-critical screens
- Add new external API integrations without documenting them in `architecture.md`

**Conversation engine boundaries:**
- Modify the system prompt in `systemPrompt.md` without explicit approval
- Change the 15-dimension profile extraction logic arbitrarily
- Add hardcoded career recommendations (must always use O*NET + profile matching)
- Remove the contradiction detection logic

**Data boundaries:**
- Hard-code any salary figures (must come from NCS scraper)
- Hard-code any job listings (must come from Internshala API)
- Hard-code government scheme data (must come from `govt_schemes` table)

### Prompt for AI Assistants
When working on this codebase, AI assistants should always:
1. Check this `rules.md` first before suggesting any library or pattern
2. Never store raw conversation content
3. Keep all user-facing text in Hinglish
4. Prefer async patterns in backend code
5. Add error handling for every external API call

---

## 5. Privacy Rules — Absolute Constraints

### Data Classification

| Data Type | Classification | Storage Rule |
|---|---|---|
| Raw conversation text | **STRICTLY PRIVATE** | On-device only, cleared after 48h inactivity |
| Career path selection | **ANONYMISED** | Stored in DB without linking to real identity |
| City + age bracket | **PSEUDONYMOUS** | Stored, used for feed personalisation |
| Skill gap analysis | **ANONYMISED** | Stored without PII |
| Opportunity click-through | **ANONYMOUS** | Aggregated only, no per-user tracking |
| Name | **PII** | Never collected unless user explicitly creates account |
| Phone number | **PII** | Never collected |
| Email | **PII** | Never collected unless user explicitly creates account |
| Financial details | **SENSITIVE PII** | Never collected, never stored |

### Anonymisation Pipeline
Every piece of data that flows from the conversation engine to the database MUST pass through `anonymiser.py`, which:
1. Strips any proper nouns (names, specific addresses)
2. Extracts only dimension signals (e.g., `family_veto: HIGH`) — not the raw text
3. Generates a random session token that is NOT linked to device ID or IP address

### Data Deletion
When a user requests data deletion (Settings → Delete My Data):
1. All entries in `user_career_paths`, `skill_gaps` linked to their session token are deleted
2. Their entry in `anonymised_users` is deleted
3. Their FCM token is deregistered
4. Response to user: "Tumhara saara data delete kar diya gaya hai. Raah pe koi bhi tumhari information nahi hai."

---

## 6. Error Handling Standards

### The Golden Rule
**Every error the user sees must be in Hinglish and must never expose internal system details.**

### Frontend Error Handling

```typescript
// ✅ CORRECT — User-friendly Hinglish error
try {
  const response = await sendMessage(userInput);
  setMessages(prev => [...prev, response]);
} catch (error) {
  if (error.code === 'NETWORK_ERROR') {
    showToast('Internet connection slow lag raha hai. Thoda wait karo aur dobara try karo.');
  } else if (error.code === 'AI_UNAVAILABLE') {
    showToast('Abhi thoda busy hoon. 1-2 minute mein dobara try karo!');
  } else {
    showToast('Kuch problem aa gayi. App restart karo aur dobara try karo.');
    Sentry.captureException(error); // Log for developers, not shown to user
  }
}

// ❌ WRONG — Never show technical errors to user
} catch (error) {
  alert(error.message); // "Connection refused: ECONNREFUSED 127.0.0.1:8000"
}
```

### Error Boundaries (Required on Every Screen)
Every screen that makes an API call must be wrapped in an `<ErrorBoundary>` component with a Hinglish fallback UI.

### Backend Error Handling

```python
# ✅ CORRECT — Structured error response
@router.post("/conversation/message")
async def send_message(request: MessageRequest):
    try:
        response = await claude_client.send(request.message)
        return MessageResponse(text=response.content)
    except AnthropicAPIError as e:
        logger.error(f"Claude API error: {e}", extra={"session_id": request.session_id})
        raise HTTPException(
            status_code=503,
            detail={"code": "AI_UNAVAILABLE", "message": "AI service temporarily unavailable"}
        )
    except ValidationError as e:
        raise HTTPException(status_code=422, detail=e.errors())

# ❌ WRONG — Never do this
except Exception:
    pass  # Silent failure
```

### Error Code Reference

| Code | Meaning | User-Facing Message (Hinglish) |
|---|---|---|
| `NETWORK_ERROR` | No internet or timeout | "Internet connection slow lag raha hai. Thoda wait karo." |
| `AI_UNAVAILABLE` | Claude API down | "Abhi thoda busy hoon. 1-2 minute mein try karo!" |
| `FEED_UNAVAILABLE` | Opportunity feed failed | "Opportunities abhi load nahi ho rahi. Thodi der mein dobara dekho." |
| `SESSION_EXPIRED` | 48h session expiry | "Tumhara session expire ho gaya. Nayi conversation shuru karte hain!" |
| `RATE_LIMITED` | Too many requests | "Thoda slow karo! 1 minute mein dobara try karo." |
| `INVALID_INPUT` | Validation error | "Yeh valid input nahi hai. Dobara check karo." |

---

## 7. API Design Standards

### RESTful Conventions

```
GET    /api/v1/opportunities/feed          # Get personalised opportunity feed
POST   /api/v1/conversation/message        # Send a conversation message
POST   /api/v1/career/analyse              # Trigger career path analysis
GET    /api/v1/career/paths/{session_id}   # Get career paths for session
POST   /api/v1/gap/analyse                 # Run skill gap analysis
DELETE /api/v1/user/data                   # Delete all user data
GET    /api/v1/health                      # Health check
```

### Response Format (always consistent)

```json
// ✅ Success response
{
  "success": true,
  "data": { ... },
  "meta": {
    "timestamp": "2026-07-15T06:00:00Z",
    "version": "1.0"
  }
}

// ✅ Error response
{
  "success": false,
  "error": {
    "code": "AI_UNAVAILABLE",
    "message": "AI service temporarily unavailable"
  }
}
```

### Versioning
All endpoints must be under `/api/v1/`. When breaking changes are needed, create `/api/v2/` endpoints and deprecate v1 with a 6-month notice.

---

## 8. Frontend Coding Standards

### Component Rules
- Every component must be a functional component (no class components)
- Every component must have TypeScript types for all props
- Components must not be longer than 150 lines — split into sub-components
- No business logic in UI components — use custom hooks

### Naming Conventions

```typescript
// ✅ Correct naming
const ConversationScreen: React.FC<ConversationScreenProps> = () => { ... }
const useConversation = () => { ... }  // Custom hook
const CHAT_BUBBLE_MAX_WIDTH = 280;     // Constants
type MessageRole = 'user' | 'assistant';  // Types

// ❌ Wrong naming
const conversation_screen = () => { ... }  // snake_case for components
const Conv = () => { ... }                  // Unclear abbreviation
```

### Style Rules

```typescript
// ✅ Always use StyleSheet.create()
const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: colors.background,
    padding: dimensions.spacing.md,
  },
  messageText: {
    fontFamily: fonts.body,
    fontSize: 16,
    color: colors.textPrimary,
  }
});

// ❌ Never use inline styles
<View style={{ flex: 1, backgroundColor: '#1a1a2e', padding: 16 }}>
```

### Hinglish String Management

```typescript
// ✅ All user-facing strings in a separate strings file
// src/constants/strings.ts
export const STRINGS = {
  conversation: {
    welcomeMessage: "Hey! Chill raho — yeh koi test nahi hai. Bas baat karte hain.",
    thinkingIndicator: "Soch raha hoon...",
    errorMessage: "Kuch problem aa gayi. Dobara try karo.",
    sessionExpired: "Tumhara session expire ho gaya. Nayi conversation shuru karte hain!",
  },
  opportunities: {
    noResults: "Abhi tumhare liye koi matching opportunity nahi mili. Kal check karo!",
    loading: "Tumhare liye opportunities dhundh raha hoon...",
  }
}

// ❌ Never hard-code strings in components
<Text>Hey! Chill raho — yeh koi test nahi hai.</Text>
```

---

## 9. Backend Coding Standards

### Async First

```python
# ✅ Always async for I/O operations
async def send_to_claude(message: str, context: ConversationContext) -> str:
    async with anthropic.AsyncAnthropic() as client:
        response = await client.messages.create(
            model="claude-3-5-sonnet-20241022",
            max_tokens=500,
            messages=context.to_claude_format()
        )
    return response.content[0].text

# ❌ Never synchronous for I/O
def send_to_claude(message: str) -> str:
    client = anthropic.Anthropic()
    response = client.messages.create(...)  # BLOCKS the event loop!
    return response.content[0].text
```

### Type Hints Required

```python
# ✅ Full type hints everywhere
from pydantic import BaseModel
from typing import Optional, List

class MessageRequest(BaseModel):
    session_id: str
    message: str
    language_preference: str = "hinglish"

async def process_message(request: MessageRequest) -> MessageResponse:
    ...

# ❌ No type hints
def process_message(request):
    ...
```

### Dependency Injection

```python
# ✅ Use FastAPI's Depends() for shared resources
from fastapi import Depends
from app.db.database import get_db
from sqlalchemy.ext.asyncio import AsyncSession

@router.post("/conversation/message")
async def send_message(
    request: MessageRequest,
    db: AsyncSession = Depends(get_db),
    claude: ClaudeClient = Depends(get_claude_client)
):
    ...
```

### Logging

```python
import logging
logger = logging.getLogger(__name__)

# ✅ Structured logging with context
logger.info("Conversation message processed", extra={
    "session_id": request.session_id,
    "profile_completeness": profile_state.completeness,
    "response_time_ms": response_time
})

# ❌ Never use print()
print(f"Processing message for {user_id}")
```

---

## 10. Database Rules

### Migration Rules
- NEVER modify an existing migration file after it has been applied
- Every schema change requires a new migration: `alembic revision --autogenerate -m "description"`
- All migrations must be tested on a copy of production data before applying
- Always write a downgrade migration alongside the upgrade

### Query Rules

```python
# ✅ Use async SQLAlchemy queries
from sqlalchemy import select
from app.models.opportunity import Opportunity

async def get_opportunities_for_city(db: AsyncSession, city: str) -> List[Opportunity]:
    result = await db.execute(
        select(Opportunity)
        .where(Opportunity.city == city)
        .where(Opportunity.is_remote == True)
        .order_by(Opportunity.fetched_at.desc())
        .limit(50)
    )
    return result.scalars().all()

# ❌ Never raw SQL strings
await db.execute(f"SELECT * FROM opportunities WHERE city = '{city}'")  # SQL injection!
```

### Index Requirements
The following columns must have database indexes:
- `anonymised_users.session_token` (unique index)
- `opportunities.city` + `opportunities.is_remote` (composite index)
- `opportunities.expires_at` (for cleanup queries)
- `user_career_paths.user_id` (foreign key index)
- `skill_gaps.user_id` + `skill_gaps.path_id` (composite)

---

## 11. Testing Requirements

### Coverage Targets
- Backend: minimum **70% code coverage** (enforced by CI)
- Frontend: minimum **60% coverage** for business logic hooks
- 100% coverage required for: `anonymiser.py`, `profile_extractor.py`, `contradiction_detector.py`

### Test Categories

```
Unit Tests:
- Every function in core/ must have a unit test
- All Pydantic schemas must have validation tests
- All utility functions must have tests

Integration Tests:
- Every API endpoint must have an integration test
- Claude API integration must be tested with mocked responses
- Database operations must be tested against a real test DB

End-to-End Tests (manual, pre-release):
- Full conversation flow from onboarding to career paths
- Opportunity feed loading and filtering
- Data deletion flow
```

---

## 12. Git Workflow

### Branch Naming
```
feature/short-description          # New features
fix/short-description              # Bug fixes
refactor/short-description         # Code refactoring
test/short-description             # Adding tests
docs/short-description             # Documentation only
```

### Commit Message Format
```
type(scope): short description

# Types: feat, fix, refactor, test, docs, chore
# Scopes: conversation, gap-mapper, feed, auth, db, ui, api

# Examples:
feat(conversation): add contradiction detection to profile extractor
fix(feed): resolve Internshala API timeout on slow connections
docs(rules): add AI coding boundaries section
```

### Branch Protection Rules
- `main` branch requires: 1 approving review + all CI tests passing
- `develop` branch requires: all CI tests passing
- No force pushes to `main` or `develop`

---

## 13. Performance Rules

### Frontend
- Maximum bundle size: 30MB
- All images must be compressed (max 200kb per image)
- Lazy load screens that are not in the initial tab bar
- Opportunity feed must use FlatList with `windowSize={5}` (not ScrollView)
- Conversation messages must use FlatList with `inverted` prop

### Backend
- All external API calls must have a **timeout of 10 seconds**
- Claude API calls: stream responses (don't wait for full completion)
- Database queries: never fetch more than 100 rows without pagination
- Opportunity feed must be served from Redis cache, not fresh DB query on every request
- Celery tasks for feed refresh must complete within 10 minutes

### Database
- All queries that filter by `city` or `is_remote` must use indexed columns
- Never load full conversation history for every message — use a sliding window of 15 messages
- Paginate any list response with more than 50 items

---

## 14. Security Rules

### API Key Management
```python
# ✅ Load from environment, never hardcode
from app.config.settings import settings
client = anthropic.Anthropic(api_key=settings.ANTHROPIC_API_KEY)

# ❌ Never hardcode
client = anthropic.Anthropic(api_key="sk-ant-api03-...")
```

### Input Validation
- ALL user inputs must be validated with Pydantic schemas before processing
- Maximum message length: 2,000 characters (prevent token stuffing)
- Minimum message length: 2 characters (prevent empty message spam)
- City field: validate against an approved list of Indian cities

### Rate Limiting
- 60 requests/minute per session token (FastAPI middleware)
- 10 conversation messages/minute per session (conversation-specific limit)
- If rate limit exceeded: return 429 with Hinglish error message

### Content Safety
- All Claude API prompts must include an instruction: "If the user expresses thoughts of self-harm or crisis, respond with empathy and the iCall helpline number (9152987821). Do not attempt to provide mental health counselling."
- Never store or log the content of messages that trigger the crisis response

---

*Raah | Team System32 | Gwalior, MP | June 2026*  
*This rules document is binding on all contributors, human and AI.*
