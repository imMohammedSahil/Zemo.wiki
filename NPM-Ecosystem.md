# Modular NPM Ecosystem

Zemo exposes thirteen decoupled, production-grade packages published to npm:

---

## Creative UI Packages

### react-rainy-glass
- **Purpose**: Procedural canvas shader simulating rain droplets sliding down a glass surface with surface tension.
- **Installation**: `npm install react-rainy-glass`
- **Key Features**: Physics-based droplet merging, gravitational acceleration, and zero external shader dependencies.

### react-ai-progress-loader
- **Purpose**: Multi-stage progress indicators keeping users informed during multi-second LLM inference tasks.
- **Installation**: `npm install react-ai-progress-loader`
- **Key Features**: Micro-step animation, live elapsed timers, and configurable phase labels.

### magnetic-cursor-pill
- **Purpose**: Smooth kinetic mouse-following pill with damping inertia.
- **Installation**: `npm install magnetic-cursor-pill`
- **Key Features**: Configurable lerp factor (default `0.14`), boundary detection, and performance-optimized `requestAnimationFrame` loop.

### scroll-ambient-audio
- **Purpose**: Ambient sound engine dynamically tied to window scroll position.
- **Installation**: `npm install scroll-ambient-audio`
- **Key Features**: AudioContext unlock on first user gesture, smooth volume attenuation based on page depth.

---

## Retail & E-Commerce Packages

### retail-price-normalizer
- **Purpose**: Cleans messy retail currency strings (`₹43,999.00` to `43999`), extracts Amazon ASINs, and normalizes Flipkart PIDs.
- **Installation**: `npm install retail-price-normalizer`
- **Key Features**: Zero dependencies, linear execution time, CLI support via `npx retail-price-normalizer`.

### ecommerce-title-condenser
- **Purpose**: Strips marketing buzzwords, warranty fluff, and bracketed seller noise from product titles.
- **Installation**: `npm install ecommerce-title-condenser`
- **Key Features**: Linear-time bracket stripping, buzzword catalog filtering, and configurable word limits.

### deal-score-calculator
- **Purpose**: Evaluates deal quality on a scale of 0 to 10 by analyzing current discounts against historical moving averages.
- **Installation**: `npm install deal-score-calculator`
- **Key Features**: Volatility-adjusted rating, percentile calculation, and clear buy/wait signals.

### cross-store-arbitrage-matrix
- **Purpose**: Compares final net checkout pricing across multiple e-commerce platforms.
- **Installation**: `npm install cross-store-arbitrage-matrix`
- **Key Features**: Bank card discount parsing, coupon code deduction, and lowest-cost vendor identification.

### no-cost-emi-calculator
- **Purpose**: Computes effective savings on no-cost EMI schemes versus standard loan amortizations.
- **Installation**: `npm install no-cost-emi-calculator`
- **Key Features**: Merchant upfront discount calculation, GST reconciliation, and monthly installment breakdown.

---

## Cloud Reliability & AI Packages

### resilient-mail-failover
- **Purpose**: Multi-tier cascading email dispatcher overcoming cloud platform SMTP egress port restrictions.
- **Installation**: `npm install resilient-mail-failover`
- **Key Features**: Tier 1 Brevo HTTPS -> Tier 2 Resend HTTPS -> Tier 3 Nodemailer SMTP fallback.

### aspect-sentiment-miner
- **Purpose**: Extracts structured sentiment across Performance, Display, Battery, and Value dimensions from raw reviews.
- **Installation**: `npm install aspect-sentiment-miner`
- **Key Features**: LLM extraction with deterministic heuristic fallback when offline.

### fail-open-email-validator
- **Purpose**: Real-time email address and deliverability validation with strict fail-open timeout safety.
- **Installation**: `npm install fail-open-email-validator`
- **Key Features**: Syntax validation, MX record resolution, disposable domain blocking, and guaranteed non-blocking timeout safety.

### reentrant-cron-mutex
- **Purpose**: Non-blocking mutex guard preventing cron jobs from overlapping and deadlocking datastores.
- **Installation**: `npm install reentrant-cron-mutex`
- **Key Features**: Async lock acquisition, configurable timeout auto-release, and lock metrics.
