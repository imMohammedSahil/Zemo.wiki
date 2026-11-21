# System Architecture & Technical Specifications

This document outlines the internal architecture, automation subsystem, cognitive distillation pipeline, and concurrency safeguards implemented in Zemo.

---

## Browser Automation Pipeline

Zemo implements a two-stage fallback extraction engine designed to optimize performance while bypassing anti-bot measures:

```mermaid
flowchart TD
    Req["Target Product URL"] --> Validate["URL Validation & Domain Whitelist"]
    Validate --> FastPath["Stage 1: Cheerio HTTP GET"]
    FastPath --> Check{"Anti-Bot / Captcha Detected?"}
    Check -->|No| Parse1["Sub-Second HTML Element Extraction"]
    Check -->|Yes| Stage2["Stage 2: Playwright Chromium Headless"]
    Stage2 --> Stealth["Stealth Plugin & Dynamic User-Agent"]
    Stealth --> Render["Full Client-Side JS DOM Render"]
    Render --> Parse2["DOM Tree Extraction"]
    Parse1 --> Standardize["Standardize Catalog Schema"]
    Parse2 --> Standardize
```

### Stage 1: Cheerio Sub-Second Extraction
- Sends a lightweight HTTP request with optimized browser headers.
- If product titles and pricing are resolved cleanly without triggering verification walls, metadata is extracted in under 800 milliseconds.

### Stage 2: Headless Playwright Chromium Fallback
- Triggered automatically when anti-bot triggers ("Robot Check", captcha pages, or obfuscated dynamic DOMs) are encountered.
- Emulates genuine browser sessions with viewport configuration, dynamic scrolling, and mouse movements to extract prices, bank offers, and customer review elements.

---

## Cognitive Intelligence Pipeline

```mermaid
flowchart LR
    RawReviews["Raw User Reviews & Offers"] --> Prompt["Prompt Engineering & Structured JSON Schema"]
    Prompt --> Gemini["Google Gemini 2.5 Flash API"]
    Gemini --> Validate{"Valid JSON Schema?"}
    Validate -->|Yes| Output["Aspect Scores & Sentiment Map"]
    Validate -->|No| Fallback["Heuristic Sentiment Fallback"]
    Fallback --> Output
```

### Aspect-Based Sentiment Mining
Consumer sentiment is partitioned into four functional dimensions:
- **Performance**: Processing speed, responsiveness, and thermal behavior.
- **Display**: Panel color accuracy, brightness, and refresh rate.
- **Battery**: Charge longevity and drain under load.
- **Value**: Overall quality relative to current retail price.

### Cross-Store Arbitrage Matrix
The arbitrage engine evaluates competing offers across retailers by computing:
- Base listed price.
- Instant bank card discounts (e.g., HDFC, ICICI instant cashback).
- Shipping overheads and merchant promotions.
- Final net acquisition cost for optimal purchasing decisions.

---

## Concurrency Control: Reentrant Cron Mutex

To prevent concurrent scraping jobs from colliding or causing database deadlocks during high-latency scraping runs, all cron operations are guarded by an asynchronous reentrant mutex:

```mermaid
sequenceDiagram
    participant Cron as Scheduler Daemon
    participant Mutex as Reentrant Mutex
    participant Worker as Scraping Worker

    Cron->>Mutex: Acquire Lock (Surveillance Task)
    alt Lock Available
        Mutex-->>Cron: Granted (Active Lock)
        Cron->>Worker: Execute Price Surveillance
        Worker-->>Cron: Task Complete
        Cron->>Mutex: Release Lock
    else Lock Held by Previous Run
        Mutex-->>Cron: Rejected (Execution Skipped)
        Note over Cron: Prevents worker overlap and DB deadlock
    end
```
