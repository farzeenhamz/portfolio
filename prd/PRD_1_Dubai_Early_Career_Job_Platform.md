# PRD 1: Dubai Early Career Job Platform

**Version:** 0.2 (concept stage) | **Date:** 8 December 2026 | **Author:** Farzeen Hamza
**Drafting note:** The problem, the idea and the feature decisions are Farzeen's. Research gathering and drafting were AI assisted, and Farzeen checked the sources and figures.

> **Status box (show at the top of the page)**
> This is a concept and research project. Nothing is built, launched, connected to live feeds or tested with candidates or employers. The research is secondary: published surveys, news reports and public posts by job seekers and recruiters. No interviews were done. Any numbers below are quoted from their sources and are not results of this product.

---

## 1. Summary in plain words

Early career candidates in Dubai (students, graduates, interns, trainees and people with up to 3 years of experience) apply to many jobs and often hear nothing back. Recruiters, on the other side, receive huge piles of similar, AI polished CVs and struggle to see real ability.

This product is a Dubai focused job platform that does four things differently:

1. Shows only jobs from trusted sources, each with its source, a direct apply link and a "last checked" date.
2. Lets candidates build a private, evidence based profile (projects, certificates, assessment results) instead of a keyword filled CV.
3. Gives recruiters short evidence cards that explain why a candidate matches, and never rejects anyone automatically.
4. Shows candidates where their application stands, and asks employers for a short reason when they say no.

## 2. Problem statement

**For candidates.** Never hearing back is the top frustration, and a first role in the UAE is hard because many "entry level" jobs ask for experience.
**For recruiters.** Application volume has grown, many applications look alike, and it is hard to tell genuine skill from polish.
**For the market.** Trust is low on both sides. Candidates doubt that anyone reads their application. Employers doubt that CVs are accurate.

## 3. Evidence from real sources

How to read this table: "Type" says who produced the figure. Survey results mostly come from vendors with their own interest and mostly from the US or UK, so they show the shape of the problem and do not prove the size of it in Dubai.

| # | What was reported | Source and date | Type | How far I trust it for Dubai |
|---|---|---|---|---|
| E1 | 57.5% of job seekers said applying and never hearing back was among their greatest frustrations, the top challenge for the third year in a row | iHire, 2026 State of Online Recruiting, press release 5 Nov 2026 | Vendor survey | Medium. US focus |
| E2 | 53% of job seekers were ghosted in the past year, a three year high | Criteria report, covered by Fortune, 20 Mar 2026 | Vendor survey | Medium. Mostly US |
| E3 | Among 1,002 US workers: 60% said not knowing if a human saw their CV was frustrating; 58% said re-entering CV details already listed; 55% said no updates or feedback; 52% said automated rejection emails with no explanation | Monster and Pollfish, Feb 2026 | Vendor survey | Medium. US only |
| E4 | 66% said an employer stopped communicating after they had spoken with someone at the company | Allwork.Space report, 30 Sep 2026 | News report of a survey | Low to medium. Check original survey |
| E5 | 67% of UK hiring managers said AI generated applications increased time to hire; 48% said they create notable challenges | Robert Half, covered by Staffing Industry Analysts, 14 Sep 2026 | Vendor survey | Medium. UK |
| E6 | Greenhouse's CEO describes an "AI doom loop": many similar AI generated resumes, with recruiters using their own AI to sort them | Fast Company article | Executive opinion | Low. Opinion, but widely repeated |
| E7 | In a Middle East report, 55% of recruiters said higher application volume has increased hiring time | HR Brew (Middle East employers) | Trade press | Medium. Regional. Read the original before use |
| E8 | Recruiters say applicant tracking systems do not auto reject CVs for formatting; the real cause is volume that no one can read | HCA Magazine | Trade press | Medium |
| E9 | New Zealand study: about 40% got little or no feedback, 25% applied to a role already filled, about 10% saw a role that looked fake | Staffing Industry Analysts, 28 Oct 2026 | Vendor survey | Medium. Shows freshness is a real issue |
| E10 | Fewer true entry level roles in the UAE; employers expect internships, portfolios and digital skills. In India, 70% of job seekers say a first role is harder than a few years ago | Khaleej Times | News | Medium |
| E11 | Older Bayt.com and YouGov surveys of UAE fresh graduates: finding a job was the top challenge, employers wanting prior experience was the biggest obstacle (52%), and 73% said their university did not help them find opportunities | Bayt.com press releases (surveys from about 2015 to 2016) | Vendor survey, old | Low. Use only to show the problem is long standing |

**Platform facts used (vendor and official claims):**

| Claim | Source | Status |
|---|---|---|
| Dubai Careers covers jobs from 45+ government entities | Gulf News report | Confirmed via news. Portal page not opened |
| Simplify checks 50,000+ company career pages every hour | Simplify's own site | Company claim, not audited |
| Jobright has 8 million active listings and 400,000+ new jobs a day | Jobright press release, 25 Jun 2024 | Vendor claim, from 2024 |
| LinkedIn re-checks ATS partner XML feeds every 6 hours | LinkedIn release notes | Schedule, not a guarantee a job is still open |
| LinkedIn re-checks job board feeds every 24 hours | Microsoft Learn feed FAQ | **Not confirmed by me. Do not publish until checked** |

## 4. Who it is for (proto personas)

These are made up to organise the research. They are not real people and no one was interviewed.

- **Aisha, final year student.** Wants an internship. Has class projects but no work history. Needs to show proof of skill.
- **Rohan, graduate on a visa.** Needs employers who can sponsor or who hire expats. Needs to know early whether a job suits his visa.
- **Meera, junior analyst with 2 years.** Switching fields. Needs honest matching and a way to show transferable skills.
- **Recruiter, mid size Dubai company.** Gets many similar applications. Wants a shortlist with reasons.
- **Employer with a confidential hire.** Wants to approach people quietly, without exposing a private posting.

## 5. Goals and non goals

**Goals**
1. Candidates can see where every application stands.
2. Every job shows its source and when it was last checked.
3. Recruiters see evidence, not only keywords.
4. Candidates control what recruiters see.

**Non goals (what this product will not do)**
- Will not claim to list every vacancy in Dubai.
- Will not scrape LinkedIn or any site that forbids it.
- Will not give a universal skill percentage.
- Will not use AI text detectors on CVs.
- Will not automatically reject anyone.
- Will not charge candidates to apply or for recruiter access.
- Will not promise that every employer replies.

## 6. Product principles

1. **Source first.** No source and link, no listing.
2. **Fresh or flagged.** Show the last checked date and hide or flag stale jobs.
3. **Evidence over polish.** Proof beats well written claims.
4. **Humans decide.** AI organises information. A person makes the hiring decision.
5. **Candidate owns the data.** Private by default.
6. **Honest limits.** Show what we do not know.

## 7. Scope

**MVP (first release, Dubai, early career)**
- Job feed from public ATS pages and official sources (Greenhouse, Lever, Ashby, employer career pages, Dubai Careers).
- Job cards with source, apply link, last checked date and visa/sponsorship note when the employer states it.
- Candidate profile with projects, certificates and links, private by default.
- Application tracker with stages, filled in by the candidate at first.
- Recruiter evidence cards (manual shortlist view).

**Needs a partner or employer agreement (not available on day one)**
- Employer status updates and short reasons.
- Authorised confidential roles.
- Assessment and credential provider links.
- LinkedIn listings (only through an authorised feed or partnership).
- Verified recruitment partners.

**Later**
- Skill gap suggestions with learning links.
- Employer dashboard.
- Arabic interface.

## 8. User flows (described in steps)

**Candidate flow**
1. Sign up, choose "student", "graduate" or "junior professional".
2. Answer friendly prompts (interests, education, projects). Skip anything.
3. Add proof (links, files, certificates). Set what recruiters may see.
4. Browse or search jobs with filters.
5. Open a job card. See source, date checked and an explanation of fit ("matches because…", "gap: …").
6. Apply on the employer's own page. Save it to the tracker.
7. Update the stage or receive an employer update. See the reason if given.

**Recruiter flow**
1. Create a company account and verify the company.
2. Post or connect a job.
3. See candidates as evidence cards, each explaining the match.
4. Move candidates between stages. Add a short reason on rejection.
5. Candidate gets a notification.

**Confidential opportunity flow**
1. Employer or verified recruiter submits a role and confirms authorisation.
2. Platform labels it "confidential, authorised by employer". With no open vacancy it is labelled "talent pool opportunity".
3. Candidates who opted in can see it. Identity is shared only if the candidate agrees.

## 9. Functional requirements

Priority: **M** = MVP, **P** = partner dependent, **L** = later.

| ID | Requirement | Priority |
|---|---|---|
| JP-F01 | Every job shows source name, direct apply link and last checked date | M |
| JP-F02 | Jobs not re-checked within a set window are flagged "may be closed" | M |
| JP-F03 | Search and filters: role, company, location, experience, skills, education, salary, job type, remote or hybrid or on site, date, source, freshness | M |
| JP-F04 | Show visa or sponsorship note only when the employer states it | M |
| JP-F05 | Candidate profile with projects, education, certificates, links | M |
| JP-F06 | Profile private by default, with per section visibility control | M |
| JP-F07 | Fit explanation on each job: what matches and what is missing | M |
| JP-F08 | Candidate application tracker with stages | M |
| JP-F09 | Recruiter evidence card (summary, proof links, match reasons) | M |
| JP-F10 | No automatic rejection. A person must move a candidate to "not selected" | M |
| JP-F11 | Notifications on stage changes | M |
| JP-F12 | Employer updates stages and gives a short reason | P |
| JP-F13 | Confidential roles with employer authorisation and clear label | P |
| JP-F14 | Assessment and credential links showing provider, date and score as given | P |
| JP-F15 | Verified recruiter and employer badges | P |
| JP-F16 | Skill gap suggestions with learning links | L |
| JP-F17 | Report a fake or stale job | M |
| JP-F18 | Delete account and export data | M |

## 10. Non functional requirements

- **Privacy:** collect only what is needed; explicit consent before sharing profile data; follow UAE data protection law (PDPL), and GDPR or India's DPDP Act where those users apply. Legal review before launch.
- **Fairness:** do not use protected characteristics or AI text detection in matching. Keep an audit log of match explanations.
- **Accessibility:** WCAG 2.2 AA target.
- **Performance:** search results shown in a few seconds on a normal mobile connection (exact target set after prototype).
- **Reliability:** if a source feed fails, show "last checked" honestly instead of hiding the problem.
- **Security:** encrypt data in transit and at rest; role based access.

## 11. Data model (main tables)

- **User** (id, role, email, created_at)
- **CandidateProfile** (user_id, headline, education, interests, visibility_settings)
- **EvidenceItem** (id, profile_id, type: project/certificate/assessment/link, title, url_or_file, provider, issued_date, score_as_given, visibility)
- **Company** (id, name, verified_status, verified_by, verified_at)
- **Job** (id, company_id, title, description, location, work_mode, level, salary_range, visa_note, source_type, source_url, apply_url, first_seen_at, last_checked_at, status)
- **ConfidentialRole** (id, job_id or talent_pool_flag, authorised_by, authorised_at)
- **Application** (id, candidate_id, job_id, stage, stage_updated_at, reason_text, updated_by)
- **MatchExplanation** (id, candidate_id, job_id, matched_evidence_ids, gaps, created_at, reviewed_by_human)
- **Notification** (id, user_id, type, payload, sent_at)
- **Report** (id, job_id, reason, created_at)

## 12. Screen list

1. Landing and sign up. 2. Role choice. 3. Profile builder (friendly prompts). 4. Evidence upload. 5. Privacy settings. 6. Job search with filters. 7. Job card detail (source, last checked, fit explanation). 8. Application tracker. 9. Notification centre. 10. Learning suggestions (later). 11. Recruiter dashboard. 12. Evidence card view. 13. Stage and reason dialog. 14. Confidential roles page. 15. Company verification. 16. Report a job. 17. Account and data export.

## 13. Competitive landscape (from public information)

| Product | What it does | Gap this concept tries to address |
|---|---|---|
| LinkedIn | Large network and listings | Listings can be stale; feedback is limited |
| Simplify | Tracks company career pages, auto fills forms | US focus; claims are unaudited; no Dubai focus |
| Jobright | AI job matching with a large claimed listing count | Vendor figures; no visible freshness proof per job |
| Dubai Careers | Government jobs from 45+ entities | Government only |

Gulf job boards (such as Bayt and GulfTalent) were not reviewed for this version. Add them before any claim of a gap.

## 14. Success measures (to track in a pilot)

No targets are set because nothing has been tested. Proposed measures:
- Share of jobs showing a last checked date within 48 hours (design rule: 100% show a date).
- Share of applications with a stage update.
- Share of "not selected" outcomes with a reason.
- Candidate reports of fake or stale jobs.
- Recruiter time to shortlist (measured against a baseline taken first).
- Candidate trust score from a simple survey question.

## 15. Risks and how to handle them

| Risk | Handling |
|---|---|
| Employers will not update statuses | Make updating one click; show candidate-reported status separately; do not promise replies |
| Feeds change or block access | Use only permitted public feeds; show last checked honestly |
| Stale jobs | Freshness flag and report button |
| Bias in matching | No protected attributes; human decision; audit log |
| Privacy breach | Private by default; minimum data; legal review |
| Confidential roles leak a company's plans | Employer authorisation for every role; never infer private postings |
| Weak supply of Dubai jobs at launch | Start with a narrow set of employers and be open about coverage |

## 16. Roadmap

- **Phase 0 (now):** research, PRD, wireframes, 5 to 8 conversations with candidates and recruiters.
- **Phase 1:** clickable prototype and test with real users.
- **Phase 2:** feed of public ATS jobs for a small set of Dubai employers, candidate profiles, tracker.
- **Phase 3:** recruiter evidence cards and employer updates with 3 to 5 pilot employers.
- **Phase 4:** confidential roles, assessment links, verified partners.

## 17. Open questions and assumptions to test

1. Will Dubai employers update statuses if it takes one click?
2. Do candidates fill in a proof based profile, or do they prefer uploading a CV?
3. Which feeds can be used for Dubai employers and under what terms?
4. Do recruiters trust evidence cards more than CVs?
5. Is sponsorship information reliable enough to show?

## 18. Research method and limits

Sources were public: published surveys, news and trade reports, official pages, and public posts by job seekers and recruiters. No interviews were done and no users were tested. Most surveys are vendor run and many are from the US or UK. Figures shown here are quotes from those sources and not results of this product. The next step to turn this into real validation is 5 to 8 short interviews on each side.

## 19. Glossary

- **ATS:** applicant tracking system, the software employers use to manage applications.
- **Feed:** a regular, machine readable list of jobs published by a site.
- **Ghosting:** no reply or communication from an employer.
- **Evidence card:** a short summary of a candidate's proof and why they match.
- **Talent pool opportunity:** a chance to be considered for future roles when no vacancy is open now.
