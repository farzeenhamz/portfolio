# PRD 2: India to Switzerland Travel Companion App

**Version:** 0.2 (concept stage) | **Date:** 8 December 2026 | **Author:** Farzeen Hamza
**Drafting note:** The idea, problem and feature decisions are Farzeen's. Research gathering and drafting were AI assisted, and Farzeen checked the sources and figures.

> **Status box (show at the top of the page)**
> This is a concept and research project. Nothing is built, connected to live services or tested with travellers. The research is secondary: official pages, news reports and public traveller posts. The app would never promise a visa, appointment, booking, loan or safety outcome. Visa rules change, so the official source always wins.

---

## 1. Summary in plain words

Planning a first international trip is stressful. Visa rules are spread across several websites, appointment slots are scarce, and one missing document can cost money and time. This app is a friendly, end to end travel companion. It starts with one route, India to Switzerland, and one job: **helping a traveller get trip ready**, from visa readiness to a booked plan. It speaks warmly but is exact about official requirements, costs and what is not certain.

## 2. Problem statement

- Indian travellers make a very large number of Schengen applications, and many are refused or delayed.
- Appointment slots at application centres are hard to get in busy months, and informal agents take advantage.
- Requirements are listed on several pages and some official pages disagree on details such as processing time.
- People book flights and hotels before the visa is decided and sometimes lose money.

## 3. Evidence from real sources

| # | What was reported | Source and date | Type | Note |
|---|---|---|---|---|
| T1 | India submitted more than 1.1 million Schengen applications in 2024; about 591,000 approved and 165,000 refused, a 15% refusal rate | Gulf News, citing European Commission data | News on official data | Good. Check the EC dataset directly |
| T2 | For 2025 India had about 1.15 million applications and a 15.8% refusal rate, above the global average of 14.8% | Business Today, 24 Jun 2026; Outlook Traveller | News on official data | Good for scale |
| T3 | Indian applicants lost about ₹1.36 billion in fees on refused applications in 2024 | Gulf News | News report | Medium. Check method |
| T4 | Common refusal reasons: incomplete documents, weak proof of funds, unclear travel plans, inadequate travel insurance | Tribune India; Business Today (Jul 2025) | News | Medium. General, not Swiss specific |
| T5 | Insurance of at least EUR 30,000 is required for Schengen | Outlook Traveller | News | Verify on official page |
| T6 | Appointment slots are scarce in peak months and informal brokers book many of them | Business Today (May 2024); VisaVerge; Tribune India | News and blogs | Medium. Mostly stories, so treat as signals |
| T7 | Booking non refundable hotels and flights before approval caused losses | Business Today, Jul 2025 | News | Medium |
| T8 | Peak season backlogs may relate to higher refusal rates | Business Today, Jun 2026 | News analysis | Low to medium. A correlation, not proof |

**Official Swiss information found (the app must re-check these before use):**

| Item | What the page says | Source | Note |
|---|---|---|---|
| Processing time | 7 to 10 calendar days after submission at a VFS centre | Swiss Embassy India page, published 19 Jan 2026 | Another Swiss page says 10 to 15 working days, so the pages disagree. This is why the app must show check dates and uncertainty |
| Where to apply | Applications go through VFS Global centres in India and are processed by the Embassy of Switzerland in New Delhi | Swiss Embassy India pages | Re-check |
| Residence rule | Applicant should have lived and worked legally in India for at least six months to apply with the Swiss representation in India | Swiss Embassy India page | Re-check |
| Fee | EUR 80 for adults on the VFS checklist | VFS checklist | Re-check |
| Checklists | Separate checklists for tourist, business, visiting family, students and others | Swiss Embassy India | Use the right one per purpose |

The starting references you supplied (Swiss "Do I need a Schengen visa" and "Where to apply" pages) must be opened and read by whoever builds the visa module. They were not summarised here.

## 4. Who it is for (proto personas)

These are made up to organise the research. They are not real people.

- **Priya, first time traveller,** 27, Bengaluru. Wants a safe, simple path and fears making a mistake.
- **The Menon family,** two adults and a child. Need the right documents for each person and a budget plan.
- **Arjun, solo traveller,** 24, open to meeting a travel buddy but cautious about safety.

## 5. Goals and non goals

**Goals**
1. A traveller knows what they need, in order, and when.
2. Every visa statement shows an official link and when it was last checked.
3. A trip plan within budget with clear costs and clear "to be confirmed" labels.
4. Private data stays private.

**Non goals**
- Will not promise visa approval, a faster appointment or an appointment at all.
- Will not present AI output as an official decision.
- Will not guarantee bookings, loan approval or safety.
- Will not create public blacklists.
- Will not share passport or dependent data with a partner without explicit permission.

## 6. Product principles

1. Official sources decide. Show link, check date and uncertainty.
2. Warm but honest. Playful tone, no hiding fees or risks.
3. Verify every partner before listing.
4. User controls their data.
5. Never push users to book before the visa is clear. Prefer refundable options.

## 7. Scope

**MVP: trip readiness for India to Switzerland**
- Traveller profile (self and companions).
- Trip set up: dates, purpose, travellers, budget, interests.
- Visa readiness guide personalised from the profile, with checklist, official links, last checked date.
- Document checklist and reminders.
- Up to three itinerary options within budget, with a day by day plan and a cost breakdown marked "estimate".

**Partner dependent (separate track)**
- Optional verified visa service partner.
- Application status tracking (only via authorised integration or user update).
- Booking links and live prices.
- EMI or financing through a licensed partner.
- Opt in travel companion matching with identity checks and moderation.

**Later:** other routes and countries; more languages.

## 8. User flows

**Core flow**
1. Create profile (legal name, residence, nationality, passport type and expiry, date of birth, dependents). Gender only if an official step requires it.
2. Choose trip (Switzerland, dates, purpose, departure city, travellers, budget, interests).
3. See visa readiness: "Appears needed / not needed", steps, documents, official links, last checked date, what is uncertain.
4. Build the document pack with a checklist and reminders.
5. Optional: connect to a verified visa service. The app explains clearly who the embassy, the official application centre and a private agency are, and what each does.
6. Plan the trip: choose from three itineraries (Classic, Local feeling, Balanced).
7. Review costs and booking links. Items to confirm are marked.
8. Pay directly with the provider, or explore financing with a partner. Total repayment shown in full.
9. Optional: opt in to a companion search with mutual consent.

**Safety flow for companion matching**
Opt in, identity check, mutual consent before any profile or contact is shared, in app messaging, block and report, moderation, emergency guidance.

## 9. Functional requirements

Priority: **M** = MVP, **P** = partner dependent, **L** = later.

| ID | Requirement | Priority |
|---|---|---|
| TA-F01 | Traveller profile with companions and dependents | M |
| TA-F02 | Granular sharing controls for profile data | M |
| TA-F03 | Trip set up form | M |
| TA-F04 | Visa readiness result with reasons and "what we are unsure about" | M |
| TA-F05 | Official link and last checked date next to every visa statement | M |
| TA-F06 | Monthly review of official sources, plus recheck before application and before travel | M |
| TA-F07 | Document checklist per traveller and purpose, using the right Swiss checklist | M |
| TA-F08 | Timeline and reminders (appointment, document expiry, travel date) | M |
| TA-F09 | Clear explanation of embassy vs official application centre vs private agency | M |
| TA-F10 | Warning before booking non refundable items while the visa is pending | M |
| TA-F11 | Up to three itinerary options within budget | M |
| TA-F12 | Cost breakdown with estimate labels and "needs confirmation" tags | M |
| TA-F13 | Day by day plan and booking provider links | M |
| TA-F14 | Verified visa service partner listing | P |
| TA-F15 | Application status tracking through authorised integration or user entry | P |
| TA-F16 | Financing application via a licensed partner, with terms and total repayment shown | P |
| TA-F17 | Companion matching with mutual consent, identity check, messaging, report and block | P |
| TA-F18 | Emergency guidance for travellers | M |
| TA-F19 | Delete account and export data | M |

## 10. Non functional requirements

- **Privacy and security:** passport and dependent data are highly sensitive. Collect the minimum, encrypt, restrict access, ask explicit consent for each sharing. Comply with India's DPDP Act and GDPR where relevant. Legal review before launch.
- **Accuracy:** visa content is reviewed by a person and dated. When official pages conflict, show both and say so.
- **Accessibility:** WCAG 2.2 AA; simple language.
- **Reliability:** if a source cannot be checked, show the last good check date.
- **Moderation:** companion feature needs trained moderators and a clear reporting process before launch.

## 11. Data model (main tables)

- **User** (id, email, phone, created_at)
- **Traveller** (id, user_id, legal_name, nationality, residence_country, dob, passport_type, passport_expiry, is_dependent)
- **SharingConsent** (id, traveller_id, partner_id, fields_shared, granted_at, revoked_at)
- **Trip** (id, user_id, destination, start_date, end_date, purpose, departure_city, budget, interests)
- **VisaAssessment** (id, trip_id, traveller_id, result_text, uncertainty_notes, source_urls, source_checked_at, reviewed_by_human)
- **DocumentItem** (id, traveller_id, checklist_item, status, file_ref)
- **Partner** (id, type: visa/booking/finance, name, verified_status, verified_at)
- **VisaApplicationStatus** (id, trip_id, traveller_id, status, source: integration/user, updated_at)
- **Itinerary** (id, trip_id, style, days_json, cost_estimate_json, price_checked_at)
- **FinancingApplication** (id, trip_id, partner_id, status, terms_shown_at)
- **CompanionMatch** (id, user_a, user_b, consent_a, consent_b, created_at)
- **Report** (id, reporter_id, target_id, reason, created_at)

## 12. Screen list

1. Welcome and sign up. 2. Traveller profile. 3. Add companions. 4. Sharing and privacy settings. 5. Trip set up. 6. Visa readiness result. 7. Official sources and last checked. 8. Document checklist. 9. Timeline and reminders. 10. Who does what (embassy, centre, agency). 11. Partner list. 12. Application status. 13. Itinerary options (three). 14. Day by day plan. 15. Cost breakdown. 16. Booking links. 17. Payment or financing. 18. Companion opt in and matching. 19. Messaging. 20. Report and block. 21. Emergency help. 22. Account and data export.

## 13. Competitive landscape

Public visa services and travel planning tools exist (visa application centres, travel agents, booking sites). They were not compared in detail in this version. Add a verified comparison before any claim of a gap. The idea to test is whether one guided path, built on official sources and showing uncertainty, helps first time travellers more than scattered tools.

## 14. Success measures (for a pilot)

No targets are set because nothing has been tested.
- Share of visa statements showing a source link and check date (design rule: 100%).
- Share of users who finish the document checklist.
- Share of users who book refundable options before approval.
- Reported mistakes in visa guidance (should be zero and reviewed fast).
- User trust and clarity score from a simple survey question.

## 15. Risks and how to handle them

| Risk | Handling |
|---|---|
| Visa rules change or pages disagree | Monthly review; recheck before apply and travel; show conflicts openly |
| Users read guidance as an official decision | Labels everywhere; "official source decides" |
| Agent or partner fraud | Verify partners; clear labels; no promises of appointments or approval |
| Data breach of passport data | Minimum data; encryption; consent per share |
| Companion safety harms | Opt in, mutual consent, identity checks, moderation, emergency guidance; no claim that rules guarantee safety |
| Financing harm | Licensed partner only; full terms and total repayment shown; no pressure |
| Price and availability change | Mark as estimates; show last checked time |

## 16. Roadmap

- **Phase 0 (now):** research, PRD, wireframes, 5 to 8 conversations with travellers who applied from India.
- **Phase 1:** clickable prototype of profile, visa readiness and checklist.
- **Phase 2:** itinerary and cost module.
- **Phase 3:** one verified partner pilot (visa service or booking).
- **Phase 4:** financing partner; companion matching only after moderation is ready.

## 17. Open questions and assumptions to test

1. Will users trust a guided visa readiness result and still check the official page?
2. Can official sources be summarised without errors and kept current monthly?
3. Which visa services are willing to be verified and listed?
4. How should the app treat applicants whose residence is not India (for example, living in the UAE)? Swiss pages set a residence rule that needs checking.
5. Is companion matching safe enough to include at all?

## 18. Research method and limits

Sources were public: official Swiss and VFS pages, news reports on European Commission data and public traveller posts. No interviews were done and no users were tested. Some news figures need checking against the European Commission dataset. Official Swiss pages were found to disagree on processing time, which shows why every date and source must be shown. This is a concept, not a visa advice service.

## 19. Glossary

- **Schengen visa:** short stay visa for Schengen countries, including Switzerland.
- **VFS Global:** the commercial centre that collects applications and biometrics on behalf of embassies.
- **Embassy or consulate:** the government office that decides on the visa.
- **Private agency:** a company that helps with paperwork. It cannot decide or speed up a visa.
- **EMI:** equated monthly instalment, a loan repayment plan.
