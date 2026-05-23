---
project: "QuoteFlow"
context_type: greenfield
created: 2026-05-21
updated: 2026-05-21
checkpoint:
  current_phase: 8
  phases_completed: [1, 2, 3, 4, 5, 6, 7]
  gray_areas_resolved:
    - topic: "pain category"
      decision: "workflow friction — manual email-based process"
    - topic: "insight"
      decision: "existing tools too heavy/expensive for solo freelancers — targeting lightweight end"
    - topic: "persona scope"
      decision: "solo freelancer primary, client secondary"
    - topic: "auth method"
      decision: "email + password"
    - topic: "role separation"
      decision: "two distinct roles — freelancer panel vs client panel"
    - topic: "multi-send scope"
      decision: "MVP: one brief → one freelancer. Multi-send is v2."
    - topic: "domain rule"
      decision: "shared state machine enforcing valid transitions between parties"
    - topic: "scale evolution"
      decision: "at 100x scale becomes marketplace — not MVP concern"
  frs_drafted: 9
  quality_check_status: accepted
---

## Vision & Problem Statement

Freelancerzy i małe firmy usługowe tracą czas na ręczne zarządzanie zapytaniami ofertowymi przez e-mail — bez struktury, bez statusów, bez historii. Klienci nie wiedzą na jakim etapie jest ich zapytanie, a wykonawcy gubią się w wątkach mailowych. Koszt: utracone zlecenia, opóźnione odpowiedzi, brak powtarzalnego procesu.

Istniejące narzędzia (HoneyBook, Bonsai, generyczne CRM-y) są zbyt rozbudowane i drogie dla solo freelancerów. QuoteFlow celuje w lekki koniec rynku — jedno proste flow zamiast kombajnu.

## User & Persona

### Primary persona
Solo freelancer — jedna osoba obsługująca wielu klientów. Potrzebuje prostego panelu do śledzenia przychodzących zapytań (briefów) i odpowiadania ofertami. Sięga po narzędzie w momencie, gdy przychodzi nowe zapytanie i trzeba je ogarnąć bez gubienia się w mailach.

### Secondary persona
Klient — wysyła brief z opisem potrzeby, budżetem i terminem. Chce widzieć status swojego zapytania bez konieczności pisania follow-upów.

## Access Control

Rejestracja i logowanie: email + hasło. Dwie odrębne role z osobnymi panelami:

- **Freelancer** — widzi listę przychodzących briefów, odpowiada ofertami, zarządza statusami zapytań.
- **Klient** — widzi listę wysłanych briefów, otrzymane oferty, statusy swoich zapytań.

Brak roli admina w MVP. Brak funkcji zespołowych. Niezalogowany użytkownik trafia na stronę logowania/rejestracji.

## Success Criteria

### Primary
- Pełne flow działa end-to-end: klient wysyła brief do jednego lub kilku freelancerów → freelancer odpowiada ofertą lub odrzuca → status zmienia się automatycznie.

### Secondary
- Freelancer widzi w panelu zestawienie aktywnych briefów pozwalające porównać i priorytetyzować zapytania na pierwszy rzut oka.

### Guardrails
- Wysłany brief lub oferta nigdy nie zostaje utracona ani uszkodzona — integralność danych jest niepodważalna nawet przy błędach sieciowych czy odświeżeniu strony.

## Functional Requirements

### Registration & Profile
- FR-001: Freelancer can register and create a minimal profile (name + at least one service) with additional services added later. Priority: must-have
  > Socrates: Counter-argument: profile setup friction may cause bounce. Resolution: kept with minimal version — just name + one service to start.
- FR-002: Client can browse a freelancer's services publicly without login; registration required only to send a brief. Priority: must-have
  > Socrates: Counter-argument: forcing registration before browsing loses clients. Resolution: services are public; registration gates action (sending brief), not viewing.

### Brief & Offer Flow
- FR-003: Client can send a brief (description, budget, deadline) to one freelancer. Priority: must-have
  > Socrates: Counter-argument: multi-send adds complexity for MVP. Resolution: MVP is one brief → one freelancer. Multi-send is a v2 feature.
- FR-004: Freelancer can view incoming briefs in their panel with basic sort by date and status filter (pending/responded/completed). Priority: must-have
  > Socrates: Counter-argument: passive list without filtering becomes noise. Resolution: added basic sort + status filter.
- FR-005: Freelancer can respond to a brief with an offer (price, timeline, comment) or reject it. Offer is take-it-or-leave-it; client can reject and send a new brief. Priority: must-have
  > Socrates: Counter-argument: no counter-offer mechanism. Resolution: kept linear — client rejects and re-submits if terms don't fit. Negotiation loops are v2.
- FR-006: System transitions request status: pending → offer sent / rejected → accepted. Linear flow for MVP. Priority: must-have
  > Socrates: Counter-argument: linear status too rigid for real negotiations. Resolution: kept linear — covers the happy path; complex loops via new briefs.

### Notifications & Panels
- FR-007: Both roles receive in-app notifications on key events only: new brief received, offer received, offer accepted/rejected. Priority: must-have
  > Socrates: Counter-argument: too many notifications create noise. Resolution: limited to key events only (3 trigger types).
- FR-008: Freelancer can view all requests in a single list with status filter (no separate active/completed tabs). Priority: must-have
  > Socrates: Counter-argument: separate tabs redundant for MVP volume. Resolution: single list + status filter is simpler and sufficient.
- FR-009: Client can view a list of sent briefs with full history of received offers per brief. Priority: must-have
  > Socrates: Counter-argument considered: full history overkill for MVP. Resolution: kept — comparing offers across briefs is useful even early on.

## User Stories

### US-01: Client sends a brief to a freelancer

- **Given** a registered client viewing a freelancer's service list
- **When** they fill in a brief (description, budget, deadline) and submit it
- **Then** the brief appears in the freelancer's panel with status "pending", and the client sees it in their "sent briefs" list

#### Acceptance Criteria
- Brief contains: description, budget, deadline — all required fields
- Brief is sent to one freelancer (multi-send is v2)
- Freelancer's panel updates without manual refresh (or on next visit)

### US-02: Freelancer responds to a brief with an offer

- **Given** a freelancer viewing an incoming brief with status "pending"
- **When** they fill in an offer (price, timeline, comment) and submit it
- **Then** the brief status changes to "offer sent", the client sees the offer in their panel, and an in-app notification is triggered

#### Acceptance Criteria
- Offer contains: price, timeline, comment — all required fields
- Freelancer can alternatively reject the brief (status → "rejected")
- Client can accept the offer (status → "accepted")

## Business Logic

QuoteFlow enforces a shared state machine between freelancer and client that guarantees both parties see the same request status and prevents invalid transitions (e.g., accepting an offer that was never sent, or responding to a brief already rejected).

Inputs: actions from either party (send brief, respond with offer, reject, accept). Output: a deterministic status visible to both sides. The user encounters this as a status badge on every request that moves forward only through valid actions — no manual status editing, no conflicting states between parties.

## Non-Functional Requirements

- User-perceived response time under 1 second for any action (submitting brief, sending offer, changing status).

## Non-Goals

- **Payments / Stripe integration** — QuoteFlow manages quotes, not transactions. Payments are a separate product concern.
- **Email notifications** — MVP is in-app only. Users must be logged in to see updates. Email delivery is a v2 concern.
- **Native mobile app** — web responsive is sufficient. No native iOS/Android build.
- **Calendar / availability management** — freelancer manages their capacity outside the tool. No scheduling UI.

Note: at scale, QuoteFlow could evolve into a marketplace with discovery/search — but the MVP serves a single freelancer's workspace with known clients.

## Product Framing

- product_type: web-app
- target_scale: medium (dozens to a hundred users)
- timeline_budget:
  - mvp_weeks: 1
  - hard_deadline: null
  - after_hours_only: true
