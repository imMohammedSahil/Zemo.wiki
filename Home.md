# Zemo Engineering Wiki

Welcome to the technical engineering documentation for **Zemo**, an autonomous e-commerce price intelligence, cross-retailer pricing arbitrage, and aspect-based sentiment analysis platform.

Zemo is designed for automated data extraction, longitudinal price trajectory tracking, cross-store deal calculation, and large language model distillation across Amazon India and Flipkart.

---

## Architectural Topology

```mermaid
flowchart TD
    subgraph ClientTier["Client Tier (React 19)"]
        UI["React 19 SPA (Vite + Tailwind CSS)"]
        CanvasFX["Procedural Rainy Glass Canvas Shader"]
        AudioEng["Ambient Audio Engine"]
        StateEngine["Optimistic Wish Bell State Machine"]
        UI --- CanvasFX
        UI --- AudioEng
        UI --- StateEngine
    end

    subgraph GatewayTier["API Gateway & Security Layer"]
        Express["Express 5.x REST API Gateway"]
        RateLimiter["Sliding-Window Rate Limiter (express-rate-limit)"]
        NoSQLShield["MongoDB Parameterization ($eq Sanitization)"]
        SSRFShield["Retail Domain Regex Origin Pinning"]
        Express --- RateLimiter
        Express --- NoSQLShield
        Express --- SSRFShield
    end

    subgraph AutomationTier["Browser Automation Tier"]
        Cheerio["Cheerio Lightweight HTTP Parser"]
        Playwright["Playwright Headless Chromium Engine"]
        Stealth["Anti-Bot Bypass & User-Agent Rotation"]
        Cheerio -->|Fallback on Challenge| Playwright
        Playwright --- Stealth
    end

    subgraph CognitiveTier["Cognitive Intelligence Engine"]
        Gemini["Google Gemini 2.5 Flash API"]
        Llama["Meta-Llama-3-8B Inference Service"]
        AspectMiner["Aspect-Based Sentiment Mining"]
        DealScorer["Deal Score & Arbitrage Calculator"]
        Gemini --- AspectMiner
        Llama --- DealScorer
    end

    subgraph StorageTier["Persistence & Cache"]
        MongoDB[("MongoDB Replica Set")]
        FileCache["Deterministic Filesystem JSON Cache"]
    end

    subgraph MessagingTier["Multi-Tier Failover Email Engine"]
        Brevo["Brevo HTTPS REST API (Port 443)"]
        Resend["Resend HTTPS REST API (Port 443)"]
        SMTP["Nodemailer SMTP (Port 587)"]
        Brevo -->|Fallback on Error| Resend
        Resend -->|Fallback on Port Egress| SMTP
    end

    ClientTier -->|HTTPS / JSON| GatewayTier
    GatewayTier --> StorageTier
    GatewayTier --> AutomationTier
    GatewayTier --> CognitiveTier
    GatewayTier --> MessagingTier
    AutomationTier -->|Scraped Metadata| CognitiveTier
    CognitiveTier --> StorageTier
    StorageTier --> MessagingTier
```

---

## Core System Modules

| Subsystem | Technology Stack | Primary Function |
| :--- | :--- | :--- |
| **Frontend SPA** | React 19, Vite, Tailwind CSS, GSAP, Lenis | Interactive user interface, physics-based rain shaders, smooth inertia scroll, and reactive pricing dashboards. |
| **API Gateway** | Node.js, Express 5.x | REST API routing, rate limiting, CORS management, and input sanitization. |
| **Scraping Engine** | Playwright Chromium, Cheerio | Multi-stage extraction pipeline converting raw retail markup into structured specifications. |
| **Cognitive Engine** | Google Gemini 2.5 Flash, Llama-3-8B | LLM-driven aspect analysis, cross-store product matching, and deal quality evaluation. |
| **Persistence** | MongoDB, Mongoose 9.x | Persistent storage for product catalogs, historical snapshots, and alert triggers. |
| **Task Daemon** | Node-Cron 4.2 | Reentrant mutex-guarded background scheduler checking prices at regular intervals. |
| **Email Dispatcher** | Brevo HTTPS, Resend, Nodemailer | Multi-provider fallback cascade guaranteeing transactional email delivery past cloud egress port blocks. |

---

## Price Tracking & Scraping Lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor User as Client / User
    participant Gateway as API Gateway (Express)
    participant Scraper as Automation (Cheerio / Playwright)
    participant AI as Cognitive Engine (Gemini)
    participant DB as MongoDB Datastore
    participant Dispatcher as Resilient Mailer

    User->>Gateway: POST /product/track { url, email }
    Gateway->>Gateway: Validate URL (SSRF Safe Regex)
    Gateway->>Scraper: Scrape Product Metadata
    alt Fast Path (Cheerio)
        Scraper-->>Gateway: Raw HTML Elements Parsed
    else Challenge Detected (Robot Check)
        Scraper->>Scraper: Launch Headless Playwright
        Scraper-->>Gateway: Dynamic DOM Elements Extracted
    end
    Gateway->>AI: Distill Specifications, Aspect Sentiment, Clean Title
    AI-->>Gateway: Structured Normalization & Sentiment Scores
    Gateway->>DB: Upsert Product & Initialize Price History
    Gateway->>Dispatcher: Send Wish Set Confirmation Email
    Dispatcher->>User: Deliver Postcard Notification (Port 443 HTTPS)
    Gateway-->>User: Return 200 OK with Normalized Product
```

---

## Multi-Provider Email Failover Hierarchy

Cloud platforms (such as Render, AWS Lambda, and Vercel) frequently enforce egress firewalls on SMTP ports (25, 465, 587). Zemo resolves this via a cascading four-tier failover dispatcher:

```mermaid
flowchart LR
    Start["Send Email Request"] --> Tier1{"Tier 1: Brevo HTTPS"}
    Tier1 -->|200 OK| Delivered["Delivered"]
    Tier1 -->|Failure / Egress Block| Tier2{"Tier 2: Resend HTTPS"}
    Tier2 -->|200 OK| Delivered
    Tier2 -->|Failure / Sandbox Restricted| Tier3{"Tier 3: Nodemailer SMTP"}
    Tier3 -->|Success| Delivered
    Tier3 -->|Port Blocked| Tier4["Tier 4: Error Logged & Fail-Open"]
```

---

## Modular Open-Source NPM Ecosystem

Thirteen standalone, production-ready modules engineered within Zemo are independently published on the npm registry:

### Creative UI Components
- **react-rainy-glass**: Physics-driven canvas shader rendering procedural rain droplets and glass surface tension.
- **react-ai-progress-loader**: Multi-stage progress indicators keeping users engaged during LLM inference phases.
- **magnetic-cursor-pill**: Smooth kinetic mouse-following pill with damping inertia.
- **scroll-ambient-audio**: Scroll-linked sound engine fading atmospheric soundscapes based on scroll depth.

### Retail & E-Commerce Intelligence
- **retail-price-normalizer**: Zero-dependency currency, ASIN, and PID extraction utility.
- **ecommerce-title-condenser**: Strips promotional tags and marketing buzzwords into concise names.
- **deal-score-calculator**: Mathematical deal rating scoring discounts and historical volatility.
- **cross-store-arbitrage-matrix**: Compares net checkout totals across multiple vendors factoring bank discounts.
- **no-cost-emi-calculator**: Accurately computes reducing-balance interest offsets and upfront discounts.

### Infrastructure & Reliability
- **resilient-mail-failover**: Cascading multi-tier email dispatcher bypassing cloud port blocks.
- **aspect-sentiment-miner**: Aspect-based review sentiment distillation powered by Gemini and heuristics.
- **fail-open-email-validator**: Deliverability validator with strict timeout fail-open safety.
- **reentrant-cron-mutex**: Concurrency-safe mutex guarding scheduled scraping operations against overlap.

---

## Security & Reliability Standards

The Zemo codebase enforces zero-defect security governance:
- **0 Dependabot CVEs**: All production and transitive dependencies audited and locked against vulnerabilities.
- **0 CodeQL Alerts**: Clean static analysis for NoSQL injection, SSRF, tainted format strings, and polynomial ReDoS.
- **Sliding-Window Rate Limiting**: Uniform rate limiting on all public API endpoints preventing DoS and abuse.
- **Input Sanitization**: Strict MongoDB `$eq` parameterization and retail-domain origin pinning on all outbound HTTP calls.

---

## Repository Navigation

- [Architecture Overview](Architecture)
- [NPM Package Ecosystem](NPM-Ecosystem)
- [API Reference & Models](API-Reference)
