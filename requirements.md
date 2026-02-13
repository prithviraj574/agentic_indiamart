# Product Requirements Document (PRD): Mart-Agent

## 1. Executive Summary
**Mart-Agent** is a "Zero-Latency" Sales Agent for IndiaMart sellers. It bridges the gap between passive lead discovery (IndiaMart) and active engagement (WhatsApp). Unlike simple auto-responders, it autonomously interviews buyers to gather requirements and qualifies intent before notifying the human seller.

## 2. Problem Statement
Sellers on B2B marketplaces lose 90% of leads because manual teams are too slow to engage high-intent buyers and too overwhelmed to filter out the noise.

## 3. User Personas
* **The Seller (User):** A busy SME owner or Sales Manager dealing with 50+ mixed-quality leads daily. Needs to stop wasting time on "window shoppers."
* **The Buyer (Target):** A procurement officer or business owner who wants quick, specific answers, not spam calls.

## 4. Functional Requirements

### 4.1 Module A: The "Interceptor" (Chrome Extension)
* **[FR-A-01] Real-Time Detection:** System must detect new rows in the IndiaMart `Lead Manager` table within 5 seconds of arrival using DOM MutationObservers.
* **[FR-A-02] Data Extraction:** System must scrape:
    * Buyer Name
    * Phone Number
    * Raw Requirement Text (e.g., "Need 500kg resin")
    * Location
* **[FR-A-03] Visual Feedback:** System must inject a status indicator (e.g., "AI Processing...") next to the lead in the IndiaMart dashboard.

### 4.2 Module B: The "Brain" (Gemini 3 Flash)
* **[FR-B-01] Intent Classification:** AI must classify the lead as `SPAM`, `VAGUE`, or `SPECIFIC`.
* **[FR-B-02] Gap Analysis:** AI must identify missing "Deal-Breaker" information based on the seller's category (e.g., if Category = "Chemicals", missing = "Grade" & "Quantity").
* **[FR-B-03] Contextual Drafting:** AI must generate a "Hook" message referencing the buyer's specific query (not a generic greeting).

### 4.3 Module C: The "Conversationalist" (WhatsApp API)
* **[FR-C-01] Omni-Channel Handover:** System must initiate the chat via **WhatsApp Business API** immediately after extraction.
* **[FR-C-02] Autonomous Looping:** System must handle up to 3 turns of conversation:
    1.  *Greeting + Hook*
    2.  *Question: Missing Spec?*
    3.  *Question: Timeline/Budget?*
* **[FR-C-03] Human Escalation:** If the buyer answers the qualifying questions, the system must mark the lead as `QUALIFIED` and trigger a "Hot Lead" alert to the seller.

### 4.4 Module D: Dashboard Integration
* **[FR-D-01] CRM Tagging:** The Extension must automatically apply labels in IndiaMart (e.g., "AI-Qualifying", "Hot Lead") based on the WhatsApp conversation status.

## 5. Non-Functional Requirements
* **[NFR-01] Latency:** Total time from Lead Appearance -> First WhatsApp Message sent must be < 30 seconds.
* **[NFR-02] Resilience:** System must handle "Hinglish" (Hindi-English mix) and typos robustly.
* **[NFR-03] Compliance:** WhatsApp messages must adhere to Meta's template guidelines to avoid banning.

## 6. Success Metrics (MVP)
* **Response Time:** Reduced from ~4 hours to <1 minute.
* **Qualification Rate:** % of leads that reply to the AI agent (>20% target).
* **Seller Time Saved:** 3 hours/day (by removing manual filtering).