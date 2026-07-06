# Raah — AI Living for India

> *"In India, your career is decided by your zip code and who your parents know. Raah changes that."*

**Raah** is a free, AI-powered career guidance platform designed for Indians aged 18-24, built specifically for tier-2 and tier-3 cities. Operating in Hinglish—the language young India actually thinks in—Raah provides personalized career counseling at scale.

This project was ideated and designed for the **Samsung Solve for Tomorrow 2026** competition (Theme: AI Living for India) and the **AWS AI for Bharat Hackathon**.

## 📖 The Problem

Every year, **1.4 crore Indians turn 18**. They stand at the most important fork in their lives—and many are completely blind to their options.

- The 12th pass student who didn't crack JEE sits at home, unaware of 200 other viable careers.
- The 2nd year B.Com student chose commerce because of family pressure and is lost about the next steps.
- The 23-year-old graduate applies aimlessly on job portals with no strategy, facing constant rejection.

**The common thread:** Lack of a single trusted, personalized voice that understands their situation and tells them what to do next. Rich, urban students have private counselors; every student in tier-2 and tier-3 India is left guessing. 

## 💡 Our Solution: Raah

Raah is not a quiz or generic career content. It is a dynamic platform with three core layers working seamlessly together:

### 1. The AI Career Conversation
A real back-and-forth conversation that understands:
- What the user has enjoyed vs. tolerated in life.
- Their genuine strengths, beyond impressive titles.
- Real constraints like family expectations, financial situation, and location.

**Output:** 3 personalized career paths ranked by fit, with honest tradeoffs and exact skill gaps highlighted.

### 2. The Gap Closer
Raah maps the exact distance between where the student is and where they need to be. It surfaces the most accessible free or affordable ways to close each gap (skills, certifications, projects)—prioritized by impact.

### 3. Hyperlocal Opportunity Feed
Filtered specifically for tier-2 and tier-3 India, updating weekly with:
- Remote internships accessible from any city.
- Government schemes (e.g., PM Kaushal Vikas, Startup India seed grants).
- Competitions with prize money.
- Local companies actively hiring.

## ⚙️ Technical Architecture

| Component | Technology |
|---|---|
| **Conversational AI Engine** | Claude API (Anthropic)—prompt-engineered around common confusion patterns from user research. |
| **Career Path Mapping** | O*NET career ontology + Indian job market salary data from NCS portal. |
| **Skill Gap Analysis** | Custom ML model mapping user profiles against role requirements. |
| **Opportunity Feed** | Internshala API + Government scheme database + curated weekly updates. |
| **Multilingual Output** | Bhashini API (Government of India multilingual TTS + translation). |
| **Platform** | Progressive Web App (PWA) — works on any smartphone, no app download required. |

## 🚀 Impact

- **Immediate Goal (Year 1):** Guide 10,000 students across Gwalior and surrounding tier-2 cities, reducing the time to career clarity from months to a single session.
- **Scale Vision (Year 3):** Reach the 1.4 crore Indians turning 18 annually. Partner with state employment exchanges and colleges to embed Raah into placement cell workflows.

## 🧠 Why Raah Wins

- **Built by the User:** Designed by an 18-24 team in Gwalior living the exact problem they are solving.
- **Data-Backed:** 45 primary user surveys completed before writing a single line of code.
- **Unique Value Proposition:** Reaching 10,000 students simultaneously, in Hinglish, for free, with live market data—something human counselors cannot do.

---

*Prepared for Samsung Solve for Tomorrow 2026 & AWS AI for Bharat Hackathon.*
