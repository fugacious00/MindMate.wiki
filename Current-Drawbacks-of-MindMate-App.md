# **Technical Limitations**

**Streamlit Architecture Issues**
* Full script re-runs: every interaction re-executes the entire script → latency spikes
* Stateless by default: no built-in persistence between clicks; manual session state hacks required
* Single-threaded server: struggles beyond ~30 concurrent users; websocket drops
* Memory bloat: large DataFrames or models cached per user → RAM exhaustion

**Scalability Problems**
* Cold-start penalty: container sleeps → 12-18 s TTFB; users abandon
* No horizontal scaling: can’t add replicas behind load-balancer without shared state store
* Resource hog: each session holds open AI connection + dataframe copies

**Mobile & UX Constraints**
* Fixed vertical flow: can’t reposition widgets side-by-side on phones
* Touch targets too small: default sliders/checkboxes not optimised for thumb use
* No native gestures: swipe-to-delete, pull-to-refresh unavailable

# **Functional Limitations**

**Simulation Realism (wellness context)**
* Static mood scale: no time-series trend, no contextual prompts
* Single-turn chat: TheraBot forgets prior messages after page re-run
* No crisis escalation: keyword detection exists but no automated hand-off to live services

**Educational Value**
* No assessment engine: no CBT quizzes, no progress certificates
* Generic content: responses not personalised to user history or DSM-5 profile
* Limited scenario variety: only free-text chat; no guided programmes (e.g., 14-day anxiety course)

**Integration Issues**
* No EMR/EHR export: therapists can’t import notes
* No calendar sync: misses appointment reminders or mood-triggers
* No multi-user portal: family/counsellor can’t view anonymised dashboard

# **ARCHITECTURE TARGET**
**MindMate (post-Streamlit)**
* Front-end: Next.js 14 + TypeScript + Tailwind CSS (mobile-first, PWA)
* Back-end: FastAPI (Python) – REST + WebSocket /ws/chat for real-time TheraBot
* DB: Postgres (users, mood logs, journal entries) + Redis (cache + rate-limit)
* AI: OpenAI GPT-4 with clinician-curated few-shot prompts; fallback to GPT-3.5
* Auth: JWT access + refresh cookies; optional anonymous UUID; HIPAA-compliant BAA signed with cloud provider
* Storage: encrypted S3 bucket for PDF exports; local-device encrypted cache for offline mode
* DevOps: Docker multi-arch images, GitHub Actions CI → Vercel (front) / AWS Fargate (back), Lighthouse CI ≥ 95, Sentry crash reporting

### **MIT License**
Copyright (c) 2025 MindMate Contributors
### **DISCLAIMER**
MindMate is an educational prototype and is NOT a medical device. It does not provide diagnosis, treatment, or crisis intervention. If you are in crisis, call your local emergency number or a qualified mental-health professional immediately. By using this software you accept full responsibility for any outcomes that may arise.
