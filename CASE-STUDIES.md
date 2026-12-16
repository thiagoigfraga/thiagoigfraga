# Case studies

## 1. Payment, GPS and API services for health & delivery platforms (Tagee Tech)

**Short card**
> Built the service layer behind client platforms in healthcare and
> transport/delivery: payment integrations (Asaas, Pagar.me) with Pix and
> boleto, webhook verification, GPS and real-time map rendering with live
> location, plus address services (ViaCEP) — in Laravel/Livewire.
> *Laravel · Livewire · Alpine.js · Payment & Maps APIs*

**Long version**
- **Problem:** Two client platforms — one in healthcare, one in
  transport/delivery — needed capabilities their core product didn't have:
  taking payments beyond card, tracking vehicles/orders on a live map, and
  validating addresses reliably.
- **What I did:** I built the services that became part of the applications.
  For each need I researched the provider's tool and implemented it end to
  end: GPS service and real-time map rendering with live location for the
  transport platform; payment-provider API testing, checking webhook
  notifications actually arrived; and adjusting the platforms to accept Pix
  and boleto through Asaas. Reusable Tailwind/DaisyUI components kept the
  interfaces consistent.
- **Result:** The new services shipped into production platforms, and the
  lower-cost replacements for existing services were received as a major
  upgrade by the clients. (No usage numbers were available to me, so I don't
  claim any.)
- **Why it matters to a client:** Third-party integrations are where small
  products usually break. I research, implement, and verify them — including
  the unglamorous parts like webhook delivery — instead of leaving edge
  cases to support.

## 2. Keyword-driven process automation in Salesforce, Ariba and SAP (The Mosaic Company, via EloGroup)

**Short card**
> Ten months automating document processes across Salesforce, Ariba and SAP —
> purchase generation, invoicing and sales flows — with a keyword-driven
> Selenium + Python framework, tested screen by screen. Playwright is my
> current tool.
> *QA & Process Automation · Selenium · Python · Playwright*

**Long version**
- **Problem:** Repetitive document processes across enterprise platforms
  (Salesforce, Ariba, SAP) consumed team time and invited human error in
  purchase, invoice and sales generation.
- **What I did:** Built keyword-driven automation with Selenium and Python to
  run those flows end to end, with heavy testing and screen-by-screen
  monitoring so failures were caught where they happened, not downstream.
- **Result:** Manual, repetitive steps were replaced by automated runs the
  team could rely on, improving operational reliability. (Internal metrics
  aren't mine to publish, so I don't quote any.)
- **Why it matters to a client:** The same engineer who builds a feature can
  automate its testing and the repetitive work around it — fewer handoffs,
  fewer regressions, and processes that run the same way every time.

## 3. Active Reading Protocol — a personal Claude Code skill with a method

**Short card**
> A personal Claude Code skill I built and use: it turns dense texts into
> guided study sessions with chunked recall, Feynman checks and Anki
> flashcards instead of passive rereading. An example of how I design AI
> workflows with an explicit methodology, not just prompts.
> *AI tooling · Claude Code*
> https://github.com/thiagoigfraga/active-reading-adhd-audhd
