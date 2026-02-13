# System Design Specification: Mart-Agent

## 1. High-Level Architecture
The system uses a **Hybrid Architecture**:
1.  **Client-Side (Chrome Extension):** Acts as the "Eyes" (Reading IndiaMart).
2.  **Serverless Backend (Python/Node):** Acts as the "Hands" (Managing WhatsApp API & AI Logic).

```mermaid
graph TD
    subgraph "Seller's Browser"
        IM[IndiaMart Dashboard]
        Ext[Chrome Extension]
    end
    
    subgraph "Cloud Backend (AWS Lambda / Vercel)"
        API[API Gateway]
        Orchestrator[Agent Logic (Python)]
        DB[(State Database)]
    end
    
    subgraph "External Services"
        Gemini[Google Gemini 3 Flash]
        Meta[WhatsApp Business API]
        Buyer[Buyer's Phone]
    end

    IM -- "DOM Mutation" --> Ext
    Ext -- "1. Send Lead Data" --> API
    API --> Orchestrator
    
    Orchestrator -- "2. Analyze Intent" --> Gemini
    Gemini -- "3. Draft Strategy" --> Orchestrator
    
    Orchestrator -- "4. Send Message" --> Meta
    Meta -- "5. WhatsApp Msg" --> Buyer
    
    Buyer -- "6. Reply" --> Meta
    Meta -- "7. Webhook" --> API
    API -- "8. Update Status" --> DB
    
    DB -- "9. Polling/Socket" --> Ext
    Ext -- "10. Update UI (Green Border)" --> IM