# Support-ticket triage MVP: workflow draft for design review

*Illustrative example: a fictional team's draft, submitted to the eval-first-design-gate. The gate's output for it is in `example-output.md`.*

## Flowchart

```mermaid
flowchart TD
    F[In-product form] --> S1
    M[Email] --> S1
    S1[1. Capture ticket] --> S2[2. Extract order ID]
    S2 --> S3[3. Classify category]
    OS[(Order system)] -.-> S3
    S3 --> S4[4. Set priority]
    CRM[(CRM)] -.-> S4
    S4 --> S5{5. Route}
    S5 -- auto --> S6[6. Draft KB reply and send]
    KB[(Knowledge base)] -.-> S6
    S5 -- human --> H[Human agent queue]
    S6 --> S7[7. Create records]
    H --> S7
```

## Design notes

- Two channels: the in-product form (a free-text box, an optional Order ID field, and a category picked from a list) and email.
- The CRM and the order system show only current values (plan, order status).
- The support tool stores every ticket as received.
- Replies on the auto path are sent to the customer without review.
- Detecting legal threats or escalation requests is out of scope for the MVP.
- Data model (planned): every record is keyed by the support tool's ticket ID.

### Illustrative data

Illustrative data: invented examples to make the inputs concrete. Not a test set; no expected answers.

| Ticket ID | Channel | Ticket text | Order ID field | Customer's chosen category | Plan tier at ticket time | Order status at ticket time |
|---|---|---|---|---|---|---|
| T-1001 | in-product | "I was charged twice for this order." | 48213 | billing | Pro | delivered |
| T-1002 | in-product | "The export button does nothing when I click it." | (blank) | how-to | Free | (no order) |
| T-1003 | email | "Hi, where is my order 48731? It said shipped last week." | n/a | n/a | Free | shipped |
| T-1004 | email | "How do I add a teammate to my workspace?" | n/a | n/a | Pro | (no order) |

## Steps (one-line I/O contract each)

| # | Step | Intent | Inputs (role) | Output | Done by |
|---|---|---|---|---|---|
| 1 | Capture ticket | Keep the ticket as received | the incoming ticket | ticket ID, channel, raw text, sender, time | the support tool |
| 2 | Extract order ID | Find the order the ticket is about | in-product: the Order ID field (graded); email: the email body (graded) | order ID, or `none found` | model |
| 3 | Classify category | Decide what kind of problem it is | ticket text (graded); order status (context); in-product: the customer's chosen category (graded hint) | billing / bug / how-to / account-access / `unclear` | model, with Category guide v1 |
| 4 | Set priority | Decide how urgent it is | ticket text (graded); plan tier read from the CRM (graded) | priority P1 / P2 / P3 / `unclear` | model rates severity (high / medium / low / `unclear`) with Severity rubric v1; code reads the plan tier and looks up priority in the severity × plan-tier table |
| 5 | Route | Send the ticket to auto-reply or a human | category (graded); priority (graded) | `auto` / `human` | code, with the routing table |
| 6 | Draft KB reply | Answer the customer on the auto path | ticket text (graded); KB articles (graded) | a reply, and the KB article it cites; sent automatically | model |
| 7 | Create records | Give the customer a reference and the team a tracker ticket | outputs of steps 1–6 | a customer ticket reference, and an internal tracker ticket carrying the category, priority, route and reply | code |

## Rulebooks

- **Category guide v1** (step 3): one definition per category, plus tie-breaks (e.g. "can't log in after a payment failed → account-access").
- **Severity rubric v1** (step 4): what makes a ticket high, medium or low severity, and when to answer `unclear`.
- **Severity × plan-tier table** (step 4, config): maps severity and plan tier to P1–P3; an `unclear` severity gives an `unclear` priority.
- **Routing table** (step 5, config): human if P1, billing, account-access or any `unclear`; auto only for how-to at P2/P3.
- **Reply guidelines** (step 6): none written yet.
