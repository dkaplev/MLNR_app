# SaaS Opportunity Cookbook
Last updated: 2026-12-18 | Entries: 10/10

---

> R9 note (2026-11-14): A named, priced product kills an idea. Free checklists and enterprise quote-only suites narrow an idea; they do not automatically kill a different buyer. See individual entries for kill-condition notes.

> R10 note (2026-12-18): **DentPay REMOVED** — Chairside Payroll (chairsidepayroll.com) launched at $149/month base with direct Open Dental overnight API sync, Dentrix/Eaglesoft CSV support, tiered commissions, daily minimums, lab fees, Gusto/ADP export, BAA, and multi-office support. This is the DentPay thesis, fully built and priced. **BreakWatch REMOVED** — BreakWatch.ai is live with consumer-side API monitoring for 16 vendors, affected-file mapping, and Slack alerts. Per the cookbook's own principle, both are killed. **TillHold DROPPED** — fell below the top-10 cutoff after Square added in-app notifications and email campaigns in March 2026; Register/Terminal gap remains but narrower. **Three new entries:** IntegShield (AI integration security documentation for enterprise sales), LicenseStack (multi-state trade contractor license tracker), AgentLens (coding agent session management for engineering teams).

---

## #1 — IntegShield  ·  76/100  ·  NEW
First added: 2026-12-18 | Last updated: 2026-12-18 | Score delta this week: —

> Close your next enterprise deal faster — the AI integration security pack that answers their questionnaire in an hour, not a month.

### Score Breakdown
- Solo Buildability:   14/20  (questionnaire UI + PDF generator + DPA template library — buildable in 3 months; the LLM-vendor DPA library is the value-creating work)
- Value Clarity:       17/20  (68% of B2B SaaS have already lost or delayed enterprise deals because of AI integration security questions; the ROI is a blocked $200K deal)
- Market Timing:       16/20  (AI agents entered enterprise buying conversations in 2026; enterprise security teams have no AI-integration review framework yet — the gap is at its widest right now)
- B2B Monetisation:    16/20  ($299–$799/month is irrelevant compared to a single blocked enterprise deal; buyers know the number)
- Pull Factor:         13/20  (CTOs share "how we closed our first enterprise deal despite the security review" as case-study content; natural PLG in founder communities)

**Strengths:**
- 68% of B2B SaaS companies have already lost or delayed enterprise deals because of AI-integration security concerns (2026 State of Agentic Integrations Report, N=400+). The demand is confirmed and quantified.
- Existing questionnaire automation tools (SafeBase/Drata, Conveyor, Vanta Trust Report) require you to already have the answers. IntegShield generates answers from your AI architecture. This is structurally different.
- The DPA library for common LLM vendors (OpenAI, Anthropic, Cohere, Gemini, Mistral) is a data moat: each approved DPA makes the library more complete, and no competitor is building this for AI-first integrations specifically.

**Risks:**
- Vanta, Drata, or Lacework adds an "AI integrations" checklist module to their existing compliance platform. Any of them already has 5,000+ customers as the distribution moat.
- The market is specific: B2B SaaS companies at $500K–$5M ARR actively selling AI features to enterprises. It is real but not huge.
- Requires a solo founder to build accurate DPA content for 5+ LLM vendors. Getting legal positioning right matters.

**Verdict:** Strong buy. The pain is empirically confirmed at scale, the specific AI-integration documentation job is structurally unserved by existing tools, and a solo founder can ship an MVP in under 3 months.

### The Pitch
**Problem:** When a 10–100 person B2B SaaS company tries to sell AI-powered features to an enterprise, the security review arrives: custom data processing agreements for AI data flows, proof of data residency for LLM calls, documentation of which models see what data and whether that data is used for training, audit logs for every AI action, and sometimes a pen test report covering the agent workflows. The 2026 State of Agentic Integrations Report found that 68% of B2B SaaS companies have lost or delayed enterprise deals because of integration-related security or compliance concerns — specifically citing custom DPAs (48.5% of enterprise requirements), data residency proof (45.3%), pen test reports (41%), and audit logs (41%). A full SOC 2 audit takes 6 months and $50,000. The team needs the documentation this quarter, not next year.

**Solution:** IntegShield takes you through a 25-question guided questionnaire about your AI integrations — which models you use, what data each model receives, where data is processed and stored, what logs you keep, your incident response procedure, and your data retention policy. It outputs: a completed data processing agreement for each AI vendor in your stack (using its curated DPA library for OpenAI, Anthropic, Cohere, Gemini, and Mistral), a plain-English security posture summary for each integration, and a pre-filled AI security questionnaire response pack that answers the 50 most common enterprise security questions about AI integrations. No SOC 2 required. No security consultant needed. The first draft in under an hour.

**Target customer:** CTO or Head of Engineering at a B2B SaaS company with $500K–$5M ARR and 10–100 employees, actively selling AI-powered features to enterprises with more than 1,000 employees. The buy trigger is a lost or stalled enterprise deal, not curiosity. Buyer: CTO. Users: CTO plus sales operations during security review cycles.

**Why now:** AI agents are in enterprise buying conversations for the first time in 2026. Enterprise security teams do not yet have a standard framework for evaluating AI integration security — they are applying generic questionnaire templates to new questions about LLM data processing, training data, and agent permissions. The gap between "what enterprises now ask" and "what AI-first startups have ready" has never been wider. This is a 2026-specific problem that did not exist in 2025.

**Why they buy without being sold to:** A CTO who just lost a $200K enterprise deal because they could not answer "where is your LLM vendor's data processed, and can they use our data to train future models?" copies the security questionnaire, pastes it into IntegShield, and asks for a compliant answer pack with cited DPA clauses before the next call.

**Revenue model:** $299/month (1 AI product, standard DPA templates, up to 5 integrations documented, security posture PDF). $599/month (unlimited integrations, enterprise DPA negotiation guide, questionnaire response automation for custom questions). Annual −2 months. Free "AI security posture score" self-assessment (no documents, no PDF) as the lead magnet — generates leads from CTOs in active enterprise sales cycles.

**Unfair advantage:** First mover in AI-integration-specific security documentation. The DPA library for LLM vendors is the data moat; each approved and customer-tested DPA makes it harder to replicate. Generic security compliance platforms (SafeBase, Conveyor) store your answers — they do not generate answers from your architecture. That structural difference is permanent.

### Solo Build Plan
1. Weeks 1–2: 25-question architecture intake form; outputs a plain-English security posture summary PDF. Free tier. Ship immediately to get feedback from CTOs in enterprise sales.
2. Weeks 3–4: DPA template library for OpenAI, Anthropic, Cohere, and Gemini; questionnaire intake maps your architecture to the DPA clauses automatically.
3. Weeks 5–6: Enterprise security questionnaire response generator — maps your architecture answers to the 50 most common security review questions, with cited DPA clauses and links to vendor security pages.
4. Weeks 7–8: Stripe billing; audit log export template; questionnaire upload (paste the enterprise's custom questions).
5. Weeks 9–12: Pilot 5 AI-first B2B SaaS companies who are actively in enterprise sales cycles. Distribute via YC community, Lenny's Newsletter job board, founder Slack groups. Target: "we got the security review and are stuck."

### Critic's Assessment
**Rating:** 7/10 | **Last critique:** 2026-12-18
**Strongest part:** The 2026 Agentic Integrations Report confirms 68% of respondents have already felt this pain and can quantify it in dollars. SafeBase/Conveyor require pre-existing answers; IntegShield generates answers from your architecture. That structural difference is permanently unowned by the incumbents.
**Open question:** Does Vanta add an "AI integrations" module to its Trust Report before IntegShield reaches 100 paying customers?

---

## #2 — LicenseStack  ·  75/100  ·  NEW
First added: 2026-12-18 | Last updated: 2026-12-18 | Score delta this week: —

> Every electrician license, bond, and CE credit your company holds — expiry dates visible, bid qualification pack ready when the GC asks.

### Score Breakdown
- Solo Buildability:   16/20  (credential register + expiry alerts + document storage + PDF pack generator — straightforward CRUD SaaS, no exotic integrations required)
- Value Clarity:       17/20  (expired license = lost bid = quantified dollar loss in one sentence; "can we bid this project?" has an instant answer)
- Market Timing:       14/20  (multi-state compliance overhead has expanded significantly over 5 years; Aldervc.com August 2026 confirms no clean workflow and calls it a ripe vertical; no specific 2026 urgency trigger, but the gap is confirmed and unoccupied)
- B2B Monetisation:    15/20  ($149–$399/month is irrelevant for a contractor with $5M+ revenue; licence failure on a public works contract costs far more)
- Pull Factor:         13/20  (trade association word-of-mouth; the bid qualification packet is a shareable artifact that travels within industry networks)

**Strengths:**
- Aldervc.com (August 2026) explicitly names multi-state trade contractor licensing as one of 5 ripe verticals and confirms "No one has built a clean workflow for it because the buyer is a licensed professional who doesn't identify as a software buyer — which means there's very little competition and significant pricing power once you prove value."
- The GC-side vs. contractor-side distinction is permanently unowned: Procore SubGard and Buildertrend track sub licenses FROM THE GC'S PERSPECTIVE. LicenseStack tracks the contractor's OWN credentials FROM THEIR PERSPECTIVE. This is structurally different and not a roadmap item for any GC platform.
- The bid qualification packet (2-click PDF of all required credentials, expiry dates, and insurance certificate) is the moment the product pays for itself — contractors assemble this pack manually for every new bid today.

**Risks:**
- "Buyer doesn't identify as software buyer" is real: the audience discovery cost is high and trade association distribution requires genuine trust.
- State license complexity varies. Getting the license type taxonomy right for electrical, plumbing, and HVAC across 20+ states requires domain knowledge that takes time to earn.
- Some GC software (Procore, Buildertrend) may add a "your own license tracker" dashboard on their contractor portal. Watch roadmaps.

**Verdict:** Strong buy. Clear gap, solo-buildable, B2B pricing appropriate, word-of-mouth distribution in tight trade networks. The bid qualification packet is the killer feature that proves the product in a single use.

### The Pitch
**Problem:** A plumbing or electrical contractor operating across 3–5 states tracks 15–30 active licenses, insurance certificates, bond requirements, and continuing education credits across each principal, each specialty, and each jurisdiction — in a spreadsheet that one operations admin keeps. When the general contractor asks for a bid qualification package, the admin spends 2–4 hours hunting PDFs across email, filing cabinets, and state licensing portals. When a license expires unnoticed, the contractor cannot bid a job or must stop an active one. Multi-state compliance overhead has expanded significantly over the last 5 years as public works contracts have tightened qualification requirements. No dedicated software exists for this job from the contractor's perspective.

**Solution:** LicenseStack is the contractor's credential register. Upload each license, insurance certificate, bond, and CE requirement once: license type, issuing state, holder, expiry date, and the PDF. The system tracks expiry and sends 90/30/14-day alerts. When a bid requires a qualification package, one click generates a credential pack PDF listing all active credentials with expiry dates and insurance certificate, formatted for bid submission. The operations admin knows the status of every credential in the company in under 30 seconds.

**Target customer:** Operations manager or owner at a 10–50 person electrical, plumbing, or HVAC contractor with multi-state operations, bidding 20+ public works or commercial projects per year. The specific beachhead: electrical contractors with $5M–$50M annual revenue doing public works contracts that require bid qualification packages. Buyer: operations manager or owner. User: same person plus any admin who handles bids.

**Why now:** Aldervc.com (August 2026 vertical SaaS report) confirms no clean workflow exists for multi-state trade contractor licensing despite the gap being clear and the compliance overhead growing. The buyer is in every NECA and PHCC trade association forum describing this exact problem in spreadsheet terms. No named priced product occupies the space.

**Why they buy without being sold to:** After losing a $200K public works bid because a principal's Nebraska master electrician license had lapsed three weeks before the submission deadline, the operations lead uploads all current licenses, sees three expiring within 60 days, and books the renewals before Monday. The credential pack for the next bid takes one click.

**Revenue model:** $149/month (up to 20 credentials, 2 principals, 3 states, expiry alerts). $249/month (unlimited credentials, unlimited states, bid qualification PDF pack). $399/month (multi-entity, 10 users, GC qualification template library). Annual −2 months. 14-day free trial starting from a CSV upload of current licenses and their expiry dates.

**Unfair advantage:** The credential taxonomy — knowing which licenses require which renewals in which states — is a data moat that compounds with each customer. The bid qualification pack becomes the industry standard format for a specific trade association the moment two GCs recognise it. GC software will not rebuild around a 72-hour contractor-side credential tracker.

### Solo Build Plan
1. Weeks 1–2: Credential register (license type, issuing state, holder, expiry, document upload); 90/30/14-day expiry email alerts. Ship to 3 electrician friends for immediate feedback.
2. Weeks 3–4: Bid qualification PDF pack generator — one click produces a PDF of all active credentials sorted by type with thumbnails or expiry dates.
3. Weeks 5–6: CE tracker per principal; multi-state view dashboard showing which states the company is currently qualified in.
4. Weeks 7–8: Stripe billing; CSV import of existing licenses from a spreadsheet; 2-year retention export for record-keeping.
5. Weeks 9–12: Pilot 8 electrical or plumbing contractors via NECA forums, PHCC member groups, and AGC chapter online communities. Do not expand to a second trade until three contractors are paying.

### Critic's Assessment
**Rating:** 8/10 | **Last critique:** 2026-12-18
**Strongest part:** The GC-side / contractor-side distinction is structurally unowned and no existing vendor is on a collision path with it. The bid qualification pack is a self-evident ROI moment the demo closes on its own.
**Open question:** Does Procore or Buildertrend add a "contractor's own license tracker" module to their contractor portal before LicenseStack has 50 paying customers?

---

## #3 — BotDuty  ·  72/100  ·  IMPROVED
First added: 2026-09-23 | Last updated: 2026-12-18 | Score delta this week: +4

> Count crisis referrals, store the protocol version, and produce the attorney general report. Do not build the detector.

### Score Breakdown
- Solo Buildability:   14/20  (unchanged — counter, protocol log, disclosure log, annual export)
- Value Clarity:       14/20  (unchanged)
- Market Timing:       20/20  (up from 17 — final Colorado ADMT and Chatbot Safety Rules filed with Secretary of State on December 9, 2026. Duties start January 1, 2027 — 14 days away as of this run. First AG report due July 1, 2027. This pass still found no priced report-shell SKU. The timing window is at maximum urgency.)
- B2B Monetisation:    13/20  (unchanged)
- Pull Factor:         11/20  (up from 10 — the Jan 1 deadline is creating urgency-driven word-of-mouth in legal and AI product communities; law firms publishing December advisories become a distribution channel)

**Strengths:**
- Colorado HB26-1263: from January 1, 2027 an operator of a publicly available conversational AI service must disclose that the user is talking to AI, keep a protocol for suicidal-ideation and self-harm prompts, not present outputs as licensed professional services, and estimate age. From July 1, 2027 the operator files an annual report with the attorney general: crisis-referral counts, the protocols used, and extra metrics the AG sets — with no user identifiers.
- Final rules filed December 9, 2026, with AG Rule Opinion confirmed. The compliance shape is now known.
- Washington HB 2225, also January 1, 2027, wants the protocol and prior-year crisis-referral count on the operator's own site. Same counter, second output.
- Commerce/customer-service bots and narrow-topic bots are explicitly excluded, confirming the target market is companion and social AI products specifically.
- Search still found no priced product that files this report.

**Risks:**
- Building or selling a self-harm classifier is out of scope. The operator brings their own protocol.
- Companion-chatbot companies are a thin market. Do not sell this to every website chatbot.
- The final rules introduce nuances in the age-estimation attestation requirements. Read the December 9 filing before building the attestation log.

**Verdict:** Worth pursuing as the count, the protocol log, and the report shell. Not worth pursuing as a safety model. Timing is at peak urgency — 14 days to the first compliance date.

### The Pitch
**Problem:** A company that offers a public conversational AI product has a paperwork problem in Colorado and, if the product is a companion, in Washington. Colorado wants a disclosure, a written crisis protocol, an age estimate, a ban on pretending the bot is a licensed professional, and an annual report of how many times a crisis referral was issued — with no user identifiers — starting July 1, 2027. The final rules were filed December 9, 2026. The team either builds this log beside the product or reconstructs it from chat transcripts it should not be exporting.

**Solution:** BotDuty is the operator's log. A protocol version is stored with a date. A referral event increments a counter and stores the protocol version, not the user's name or the transcript. Disclosure events are counted the same way. The Colorado export is a report with the statutory buckets and an empty bucket for metrics the AG has not named. The Washington export is a page the operator can publish. Nothing in the product decides whether a message was a crisis.

**Target customer:** Founder or counsel at a company that operates a public conversational AI service aimed at consumers, especially a companion product. Not a clinic. Not a customer-service bot vendor unless counsel says the Colorado operator definition applies.

**Why now:** The duties start January 1, 2027. The first report is July 1, 2027. The final rules were filed December 9, 2026. This pass found no priced SKU. The metric list in the AG report is explicitly unfinished, which argues for a shell that can gain a field rather than a frozen spreadsheet.

**Why they buy without being sold to:** Counsel asks for the 2026 referral count and the protocol that was in force that week. The answer is either in the log or in a search of production transcripts.

**Revenue model:** $199/month (one bot, counter, protocol versions, both exports). $399/month (several bots, age-estimation attestation log, counsel seat). Annual −2 months. 14-day trial on a CSV of referral events the customer already counted by hand. No transcript upload.

**Unfair advantage:** The product refuses the dangerous half of the statute. Incumbents that sell watermarking or AI gateways are not filing this report.

### Solo Build Plan
1. Weeks 1–2: Protocol version log and a referral counter that rejects name, email, and free-text transcript fields.
2. Weeks 3–4: Colorado report export with the buckets named in the act and a clearly empty "AG metrics" section.
3. Weeks 5–6: Washington public-page export: protocol summary plus prior-year count.
4. Weeks 7–8: Stripe; disclosure-event counter for the repeat-notice rule; age-estimation attestation log per the December 9 final rules.
5. Weeks 9–12: Pilot 4 operators through AI-product counsel. Do not add a classifier in the pilot.

### Critic's Assessment
**Rating:** 7/10 | **Last critique:** 2026-11-14
**Strongest part:** The final rules are filed. The first compliance date is 14 days away. The log can exist before the form does.
**Open question:** Is the set of companies that are actually "operators" under HB26-1263 large enough to support a $199 product, or is it a handful of funded companion apps that will have counsel build the spreadsheet?

---

## #4 — HireNotice  ·  71/100  ·  IMPROVED
First added: 2026-09-23 | Last updated: 2026-12-18 | Score delta this week: +3

> Illinois already requires notice when AI touches hiring, promotion, or discipline. The implementing rules were withdrawn. Employers still need a register and a notice they can update.

### Score Breakdown
- Solo Buildability:   16/20  (unchanged — tool register, notice text, handbook snippet, change log)
- Value Clarity:       14/20  (unchanged)
- Market Timing:       15/20  (up from 13 — IDHR Subpart J still not republished as of December 2026, confirmed by ExecSearches December 15 guidance, Lincoln Square Law December 4 check, Legal 500 "Handbook Season" December 1 article. January 1, 2027 is 14 days away. December is handbook renewal season — employers updating policies NOW before year-end. The employer duty is live with no format and no deadline; that is the worst possible position for an in-house HR team.)
- B2B Monetisation:    14/20  (unchanged)
- Pull Factor:         12/20  (up from 11 — employment counsel referrals are more active during handbook season; law firms publishing December advisories are a distribution channel; the "which tools does the notice cover?" question is arriving in thousands of HR inboxes this month)

**Strengths:**
- Public Act 103-0804 has been in force since January 1, 2026. Failing to notify that AI is being used for covered employment decisions is its own civil rights violation.
- IDHR published proposed Subpart J on May 15, 2026 and withdrew it on June 26, 2026. No new proposal appeared in the December 4 Illinois Register (Lincoln Square Law). The statutory duties apply regardless.
- December 2026 is handbook season. ExecSearches published guidance December 15, 2026. Legal 500 published "Handbook Season Is Here, And This Year The List Is Long" on December 1, 2026 — this is the peak distribution moment for a tool that generates a compliant notice.
- Public help is still a law-firm checklist, not a priced register.

**Risks:**
- Final IDHR rules can change what the notice must say. The product has to be a register that updates, not a frozen poster.
- A free checklist covers the "what is this law" moment. The subscription only works if the tool list changes.
- Do not sell a bias audit. Firms already charge five figures for that.

**Verdict:** Worth pursuing as the notice-and-register for Illinois employers, sold as a record they can revise when IDHR republishes rules. Not a bias audit and not legal advice. December timing is peak demand.

### The Pitch
**Problem:** An Illinois employer using an AI resume screen, an AI interview score, or an AI assist on discipline has had a notice duty since January 1, 2026. The department's draft rules, which would have spelled out timing and format, were withdrawn in June 2026 and have not come back as of December 2026. Most companies in this spot have a vendor contract and no list of which tools touch which decision, and no dated notice in the handbook or on the premises. December is handbook season: HR teams are updating their employee handbooks before January 1, 2027, and the question from counsel is "where is the notice, and which tools does it cover?" The help on offer is a lawyer's checklist or a custom engagement.

**Solution:** HireNotice is the register. Each tool is a row: what decision it touches, who the vendor is, the date it was turned on, and the notice that was posted or put in the handbook. When a tool changes, the row changes and the notice is regenerated from the current statute text, with a banner that IDHR rules are not final. Export is a PDF an HR lead can hand counsel or the department. It does not score candidates and it does not claim the tool is non-discriminatory.

**Target customer:** HR lead or owner at a 30–300 person Illinois employer, or a multi-state employer with Illinois employees, that has at least one AI tool in hiring or performance. Buyer: HR or employment counsel's client. Not a company shopping for a bias audit.

**Why now:** The duty is live, the format is still unsettled, and ten months of silence is exactly when a static PDF goes stale. The next rule drop has to land on the same tool list. December is the moment when HR teams update handbooks for the new year — the demand is at its peak right now.

**Why they buy without being sold to:** Counsel asks "where is the notice, and which tools does it cover?" The HR lead either has the export or spends a week reconstructing it from vendor invoices.

**Revenue model:** $149/month (1 entity, 10 tools, notice versions). $299/month (3 entities, vendor question list, handbook clause history). $499/month (counsel seat and export for multiple Illinois locations). Annual −2 months. 14-day trial that starts from a pasted list of HR tools.

**Unfair advantage:** The product is the change log, not the essay. A law firm that republishes a checklist still does not store "we turned this screen on in March."

### Solo Build Plan
1. Weeks 1–2: Tool register and a notice draft tied to the current statutory sentence, with an on-screen note that IDHR rules were withdrawn and are not final.
2. Weeks 3–4: Version history when a tool is added or retired; PDF export.
3. Weeks 5–6: Vendor question list (what the tool decides, what data it uses) stored on the row, not scored.
4. Weeks 7–8: Stripe; handbook-snippet export.
5. Weeks 9–12: Pilot 5 Illinois HR leads through employment-counsel referrals. Update the notice template in the same week IDHR republishes rules.

### Critic's Assessment
**Rating:** 7/10 | **Last critique:** 2026-11-14
**Strongest part:** The duty is in force and the format is still unfinished. December handbook season is the highest-demand moment this product will ever see before IDHR republishes rules.
**Open question:** When IDHR republishes Subpart J, will the ATS the customer already pays for ship the notice and make the register redundant?

---

## #5 — PayClause  ·  71/100  ·  IMPROVED
First added: 2026-09-23 | Last updated: 2026-12-18 | Score delta this week: +1

> The hiring side of freelance law: a written contract, a 30-day pay cap, and a file you can hand the department of labor.

### Score Breakdown
- Solo Buildability:   16/20  (unchanged — contract checklist, due-date clock, 2-year file)
- Value Clarity:       16/20  (unchanged)
- Market Timing:       14/20  (up from 13 — Illinois Freelance Worker Protection Act amended effective August 21, 2026 (P.A. 103-417 as amended), confirming the law is being actively updated and enforced. IDOL received 24 complaints July 2024–June 2025, confirming the enforcement mechanism is live and active. This pass still found no hiring-entity software SKU.)
- B2B Monetisation:    14/20  (unchanged)
- Pull Factor:         11/20  (unchanged)

**Strengths:**
- 820 ILCS 193/15(b)(3) caps the payment date the parties may write at 30 days after the products or services are provided. Records must be kept 2 years. Late final pay can mean double the underpayment plus fees.
- NYC's Freelance Isn't Free Act is the same shape at an $800 / 120-day threshold.
- Search for hiring-company software in December 2026 still returned the statute and freelancer invoicing apps, not a clock for the Chicago agency. The IDOL report confirms enforcement via complaint — 24 complaints, 14 lacking jurisdiction (mostly pre-effective-date contracts), showing real but not yet massive enforcement.

**Risks:**
- The statute is not new. Timing is enforcement and ignorance, not a fresh signature.
- IDOL already publishes free model contracts. A template generator is not a business. The business is the clock and the retention file.
- Construction workers, employees, and government contracts are outside the Illinois act. Selling to the wrong buyer creates refunds and bad advice.

**Verdict:** Worth pursuing as a hiring-entity clock for Illinois agencies and studios, with NYC as the second city. Not a freelancer invoicing app, and not legal advice.

### The Pitch
**Problem:** A Chicago studio or agency that hires designers, editors, and writers on a string of $500+ engagements still sends a net-45 SOW and a shared-drive PDF. Illinois requires a written contract with the parties, an itemization, the rate, a payment date no later than 30 days after the work is provided, and the service dates, and the hiring entity must keep that contract for two years. If the date is missing, pay is due within 30 days of completion. NYC has the same 30-day default above $800 in 120 days. Finance tools remind the freelancer to chase. They do not tell the hiring company that the clause it just sent is outside the statute.

**Solution:** PayClause is the hiring company's register. A new engagement is in or out based on the dollar threshold and the 120-day lookback. The draft is blocked if the pay date is later than 30 days. Completion starts a clock. The contract, the delivery date, and the pay date stay in one file for two years, exportable if the department asks.

**Target customer:** Finance or operations lead at a 5–40 person Illinois agency, studio, or production company that regularly hires natural-person freelancers above $500. Second beachhead: the same role at a New York City hiring party above $800. Not a marketplace, not a freelancer, not a construction GC.

**Why now:** The Illinois Department of Labor is already the complaint desk, and it publishes the model contract because hiring entities are still getting the clause wrong. This pass still did not find a product that stops a Chicago agency from issuing a non-compliant net-60. The August 2026 amendment confirms IDOL is actively updating the law.

**Why they buy without being sold to:** After one freelancer complaint, or after counsel marks a net-60 template, the ops lead loads the last quarter of SOWs, sees which ones miss the cap, and pays for the clock before the next hire.

**Revenue model:** $149/month (25 active engagements, Illinois rules). $249/month (Illinois + NYC, 100 engagements, 2-year export). $399/month (multi-entity, accountant seat). Annual −2 months. 14-day trial on a CSV of past contracts. Position every screen as a checklist against the published statute, with a line that it is not a law firm.

**Unfair advantage:** One buyer (the hiring entity) and two statutes with the same clock. Freelancer invoicing apps will not rebuild their product around a cap that reduces the client's ability to pay late.

### Solo Build Plan
1. Weeks 1–2: Illinois threshold calculator ($500 / 120 days) and a contract checklist against the five required fields, including the 30-day cap. Ship as a free review of one pasted SOW.
2. Weeks 3–4: Engagement file, completion date, pay-due date, overdue flag, 2-year retention.
3. Weeks 5–6: NYC $800 rules as a second ruleset on the same file.
4. Weeks 7–8: Stripe; CSV import of past contracts; export pack.
5. Weeks 9–12: Pilot 6 Illinois agencies through local production and design Slack groups. Do not add more states until two of them pay.

### Critic's Assessment
**Rating:** 7/10 | **Last critique:** 2026-11-14
**Strongest part:** The statute names the fields and the cap. This pass still found no hiring-entity product.
**Open question:** Will an Illinois agency pay monthly once the first bad template is fixed, or is this a one-week cleanup?

---

## #6 — CloseQueue  ·  70/100  ·  IMPROVED
First added: 2026-11-14 | Last updated: 2026-12-18 | Score delta this week: +1

> When QuickBooks is already closed, hold the failed exports and replay them the morning the period opens — do not unlock the books.

### Score Breakdown
- Solo Buildability:   16/20  (unchanged — failed-export inbox, QBO close date, replay queue, CSV fallback — no new accounting engine)
- Value Clarity:       16/20  (unchanged — the export died; the CPA will not reopen last month)
- Market Timing:       15/20  (up from 14 — ServiceTitan help article updated October 15, 2026 and the Books and Trucks independent guide (October 2026) both confirm the vendor fix for error 6200 is still "change the closing date in QBO." No hold-and-replay added. Books and Trucks ($995/month bookkeeping service for US trade companies) explicitly documents this error class and its non-solution.)
- B2B Monetisation:    13/20  (unchanged)
- Pull Factor:         10/20  (unchanged)

**Strengths:**
- ServiceTitan help for "The account period has closed" tells the customer to edit QBO's closing date, then manually resync — still the official fix as of October 2026.
- The October 2026 Gripe Report named ServiceTitan export death when the QBO month is closed as part of its largest complaint cluster.
- Books and Trucks (October 2026) explicitly documents the error 6200 class and confirms the resolution is still a manual period-reopening workflow.

**Risks:**
- ServiceTitan or Intuit can add a hold-and-replay on the connector. That is the kill.
- A bookkeeper already parks failed batches in a folder. The subscription only works if replay is trusted enough to replace that folder.
- QBO API write-backs in a newly opened period are easy to get wrong. Start with a replay pack the human posts, not silent writes.

**Verdict:** Worth pursuing as the closed-period queue for field-service offices that already live in ServiceTitan / similar and QBO. Not a general reconciliation suite, and not a replacement for Jobber or Housecall Pro fee sync.

### The Pitch
**Problem:** An HVAC or plumbing office runs jobs in ServiceTitan and books in QuickBooks Online. On the 3rd of the month the books are closed. A late invoice, a tip, or a change to an exported item hits the connector and dies with QBO error 6200. Vendor help says change the closing date. The CPA says do not. The office manager exports to Excel, waits until next month, and re-keys. The Gripe Report's largest 2026 cluster was this class of break. Books and Trucks — an accounting service charging $995/month specifically for ServiceTitan + QBO clients — confirms error 6200 remains an unsolved manual workaround as of October 2026.

**Solution:** CloseQueue watches the connector's failure list (CSV, email, or API where available). Anything that failed because the period is closed goes on a dated queue, not back into last month. When QBO's close date moves, the queue replays in order as a pack: original document, failure text, suggested posting date, and a one-click export the bookkeeper posts. It does not unlock last month.

**Target customer:** Office manager or outsourced bookkeeper at a 5–40 person US field-service company on ServiceTitan (beachhead) plus QBO, that closes the books monthly. Buyer: the bookkeeper or owner who already fights the 6200 error.

**Why now:** Native fee sync closed the Jobber and Housecall Pro recon ideas earlier this year. The leftover complaint in the same cluster is the closed period. ServiceTitan's own article still tells you to reopen it.

**Why they buy without being sold to:** After the third failed export of a closed month, the bookkeeper drops last month's error CSV on CloseQueue, sees twelve items waiting for the 1st, and stops asking the owner to unlock QBO.

**Revenue model:** $149/month (1 QBO company, ServiceTitan CSV/email ingest, 200 queued rows). $249/month (API where available, Slack when a replay pack is ready). $399/month (3 entities, accountant seat). Annual −2 months. 14-day trial on one month of failed-export CSV. Every screen says the product does not reopen a closed period.

**Unfair advantage:** The product refuses the vendor's published workaround. Incumbent connectors are optimising for "sync now," which is what breaks the close.

### Solo Build Plan
1. Weeks 1–2: Parse ServiceTitan / QBO closed-period error text and a CSV of failed rows into a queue with original txn date vs close date.
2. Weeks 3–4: Replay pack PDF/CSV dated the first open day; do not write to QBO yet.
3. Weeks 5–6: QBO close-date read (accounting prefs) and a Slack ping when the period opens.
4. Weeks 7–8: Stripe; optional QBO bill/invoice create behind a confirm button.
5. Weeks 9–12: Pilot 6 bookkeepers who already keep a "failed export" folder. Stop if they say they will just reopen the period.

### Critic's Assessment
**Pass 1:** Bookkeepers already reopen the period or park a spreadsheet. A queue of failed rows is not $149/month.
**Pass 2:** Reopening a closed period is the CPA's nightmare, and it is still the vendor's official fix. The kill is a hold-and-replay on the ServiceTitan connector, not another bank-feed tool.
**Rating:** 7/10 | **Last critique:** 2026-11-14
**Strongest part:** The demo is the customer's own 6200 errors, and the product's rule is the one their CPA already has.
**Open question:** Will ServiceTitan or Intuit queue closed-period updates natively instead of telling the customer to change the closing date?

---

## #7 — RuleFlow  ·  70/100  ·  UNCHANGED
First added: 2026-08-16 | Last updated: 2026-12-18 | Score delta this week: —

> New federal rules become a checklist and an evidence folder — not another unread PDF in Slack.

### Score Breakdown
- Solo Buildability:   13/20  (unchanged — obligation feed plus Jira/Asana plus an evidence ZIP)
- Value Clarity:       16/20  (unchanged)
- Market Timing:       13/20  (unchanged — Cardamon still sells by demo with no published price, last verified December 10, 2026. CompliSolv at $1,200/month for community banks is the only named public-price competitor and targets a narrower segment. FRTracker is still a research evidence map without a task system.)
- B2B Monetisation:    17/20  (unchanged — $399–799 vs a sales-led global library)
- Pull Factor:         11/20  (unchanged)

**Strengths:**
- FRTracker extracts sourced obligations. It does not assign an owner, a due date, or an evidence slot.
- Cardamon does the workflow job and still has no public price, no free trial, and a 60-jurisdiction story written for banks and multi-market fintechs. A four-person community-bank team is not that buyer.
- Traceable quotes back to the Federal Register are what a small exam team can defend.

**Risks:**
- Cardamon, or FRTracker, adds a self-serve "send to Jira" tier. That is the kill.
- A wrong obligation map is a liability. The product is monitoring, not advice.
- The count of 20–200 person fintech lenders is smaller than the pitch sounds.

**Verdict:** Still worth pursuing as the self-serve US-only evidence folder. Do not claim "nobody sends regs to Jira" — Cardamon does. Claim the public price and the one-agency-family exam pack.

### The Pitch
**Problem:** A four-person compliance team at a community bank or fintech lender tracks Federal Register changes in a shared spreadsheet and a Slack channel of PDFs. CUBE and Ascent sell this to Tier-1 banks. Cardamon now extracts obligations and opens Jira tickets — by custom quote, for firms watching 60+ jurisdictions. FRTracker extracts obligations from primary text and shows evidence hashes — and it is still a research tool. When a final rule drops, nobody owns the checklist, and the exam asks for evidence that does not exist.

**Solution:** RuleFlow turns each relevant obligation into a task with an owner, a due date, and an evidence slot. It watches the agencies you care about, diffs proposed vs final, and opens Asana/Jira items mapped to the source passage. At exam time you export a folder: rule, obligation, who did what, attached proof.

**Target customer:** CCO / compliance analyst at a 20–200 person US fintech lender, community bank, or payments firm. Buyer: CCO or General Counsel. Users: the 2–6 people who currently paste Federal Register links into Slack.

**Why now:** The workflow layer exists at enterprise quote. The open primitive (FRTracker) still has not grown a task system. A four-person team needs one agency family, a public price, and an evidence folder.

**Why they buy without being sold to:** After a consent order or a nasty Federal Register notice, the CCO pastes last month's spreadsheet into RuleFlow, sees three missed effective dates, and refuses to go back to Slack PDFs.

**Revenue model:** $399/month (1 agency family + 10 users). $599/month (3 families + Jira/Asana sync). $799/month (unlimited + evidence vault + SSO). Annual −2 months. 14-day trial on a saved agency watchlist.

**Unfair advantage:** Obligation, task, and evidence for one vertical (US fintech lending / community banks), with citations back to primary text, at a price a four-person team can expense.

### Solo Build Plan
1. Weeks 1–3: Ingest daily Federal Register deltas or the FRTracker-style obligation feed; agency watchlist; obligation cards with source quotes.
2. Weeks 4–5: Task export to Asana/Jira; owner and due date; proposed-vs-final diff.
3. Weeks 6–7: Evidence upload per obligation; exam-pack ZIP/PDF.
4. Weeks 8–9: Stripe; fintech-lending template.
5. Weeks 10–12: Pilot 5 CCOs via community-bank ops groups and fintech compliance Slack.

### Critic's Assessment
**Rating:** 7/10 | **Last critique:** 2026-11-14
**Strongest part:** Cardamon proved the job and hid the price. FRTracker is still research.
**Open question:** Will Cardamon publish a starter under ~$800/month, or will FRTracker add "send to Jira"?

---

## #8 — AdvisorAlert  ·  68/100  ·  DECLINED
First added: 2026-07-31 | Last updated: 2026-12-18 | Score delta this week: −4

> Catch compliance gaps before the SEC exam does — continuous monitoring built for independent RIAs, not mega-firms.

### Score Breakdown
- Solo Buildability:   12/20  (unchanged — email sampling in a regulated context; a 5-check MVP is still the scope)
- Value Clarity:       17/20  (unchanged — a deficiency letter is a 10-second pitch)
- Market Timing:       11/20  (down from 14 — Turret ($99/month, 5 mailboxes, outbound email surveillance for small RIAs) is now a third named competitor at the micro-RIA end, confirmed October 2026. Luna Solo $199/month (calendar + marketing review) + Turret $99/month (email surveillance) now covers the core jobs separately at the same combined price as AdvisorAlert's proposed $299/month entry tier. The bundle argument is weakened but not broken.)
- B2B Monetisation:    17/20  (unchanged — $299–$799/month vs a $5K–$20K consultant)
- Pull Factor:         11/20  (down from 12 — now requires a comparison against three tools rather than two; harder to stand out in search and referral conversations)

**Strengths:**
- Turret confirms the micro-RIA market will pay for email compliance monitoring. At $99/month for 5 mailboxes (outbound only), the gap is inbound archiving and the compliance calendar. Luna Solo covers the calendar and marketing review but NOT the inbox. Hadrius covers email, chat, and social but is quote-based.
- The 1–5 person shop that needs combined inbox sampling + calendar + marketing review in one place at $299/month still does not have a single product.
- RIAs already pay consultants. A monitoring subscription is an easy comparison.

**Risks:**
- Must be sold as monitoring, not advice, or it trips adviser-registration issues.
- Luna can move archive/sampling onto Solo. Hadrius can still ship a micro-RIA starter from the same funding. Turret can add inbound archiving.
- False positives on ordinary client email destroy trust.

**Verdict:** Still worth pursuing as the inbox-sampling + calendar bundle for the 1–5 person shop. The bundle argument is narrower now that Luna Solo and Turret together cover the same jobs. Do not claim "no email compliance under $500" — Turret is $99.

### The Pitch
**Problem:** Independent registered investment advisors with $50M–$500M AUM typically have 1–5 employees, no dedicated CCO, and rely on an annual compliance consultant for $5,000–$20,000/year. Meanwhile the SEC expects continuous monitoring. Turret ($99/month) now archives and AI-scans outbound email. Luna Solo ($199/month) provides a compliance calendar and marketing review. Neither bundles inbox sampling (inbound and outbound), compliance calendar, and marketing review in one workflow at the $299 price point a micro-RIA can expense. Hadrius covers all channels but requires a sales demo and a custom quote.

**Solution:** AdvisorAlert connects to your Gmail or Outlook, samples 50 client communications per month (inbound and outbound), and flags language that could constitute testimonials, solicitations, or performance guarantees. It also maintains your compliance calendar (Form ADV due dates, custody rule filings, code of ethics deadlines) and lets you submit marketing content for a plain-English compliance check. The weekly digest is your CCO's to-do list.

**Target customer:** Principal / de-facto CCO at a 1–5 person RIA, $50M–$500M AUM, serving retail or HNW clients on Schwab, Fidelity, or Pershing. Buyer: the principal who is also the CCO.

**Why now:** Turret proved the micro-RIA will pay for email compliance monitoring. It covers outbound only. The inbox bundle gap is confirmed and the buyer is validated.

**Why they buy without being sold to:** An RIA principal who received an SEC deficiency letter for "inadequate email review" starts a free AdvisorAlert trial, connects their inbox, and sees their first flagged communication within 5 minutes.

**Revenue model:** $299/month (email sampling for 1 inbox, compliance calendar, 12 framework checks). $499/month (3 inboxes + marketing content review PDF upload). $799/month (unlimited + trade surveillance from Schwab/Fidelity custodian data feeds). Annual −2 months.

**Unfair advantage:** Inbox sampling (inbound + outbound) built for the 1–5 person shop in one product. Turret is outbound-only. Luna Solo is calendar + ads only. The bundle gap at $299 is structurally unowned.

### Solo Build Plan
1. Weeks 1–2: Free compliance calendar (ADV, custody, code of ethics deadlines) — ship as a stand-alone lead magnet.
2. Weeks 3–4: Gmail/Outlook OAuth; email ingestion; AI flag for testimonials, performance guarantees, solicitation language.
3. Weeks 5–6: Compliance calendar integration with email alerts; marketing content review (PDF/LinkedIn post upload).
4. Weeks 7–8: Stripe; free-calendar to paid-monitoring funnel.
5. Weeks 9–12: Pilot 5 micro-RIAs through Schwab advisor network referrals and IAA or NAPFA regional events.

### Critic's Assessment
**Rating:** 7/10 | **Last critique:** 2026-11-14
**Strongest part:** Turret proved the micro-RIA pays for email monitoring. The bundle gap at $299 combining inbound archiving + calendar + marketing review is confirmed and priced correctly.
**Open question:** Does Turret add inbound archiving, or does Luna add email archive to the Solo plan?

---

## #9 — AgentLens  ·  68/100  ·  NEW
First added: 2026-12-18 | Last updated: 2026-12-18 | Score delta this week: —

> One dashboard for every AI coding session your team ran this sprint — search, share, and explain what the agent changed and why.

### Score Breakdown
- Solo Buildability:   14/20  (Claude Code session files are locally accessible; a daemon + team workspace server is buildable in 3 months; Codex session reader adds 2 more weeks; building readers for all major agents before launch is the constraint)
- Value Clarity:       14/20  (the regression-blame demo is powerful but requires the buyer to already have experienced one; slightly harder to sell before the incident than after)
- Market Timing:       16/20  (4 community session management tools built in one week, November 2026; 4 agent observability OSS tools released December 16–17, 2026 — both signal the same unsatisfied demand; the OSS tools cover single-developer execution tracing, leaving the team-layer product structurally absent)
- B2B Monetisation:    12/20  ($199/month per engineering team is at the low end of the band; pricing may need to rise as the product proves value; enterprise compliance angle adds a secondary $599+ tier)
- Pull Factor:         12/20  (the "how we explained a production regression using AgentLens" blog post is naturally viral in the AI coding community; dev community shares tools quickly)

**Strengths:**
- No single vendor (Anthropic, OpenAI, Anysphere/Cursor) will ship a cross-vendor session viewer. The multi-vendor view — Claude Code + Codex + Cursor + Continue all in one timeline — is structurally unowned because each vendor is incentivised to track only their own sessions.
- 4 community session tools in one week (November 2026) + 4 OSS agent observability tools launched December 16–17, 2026 (AgentPlay, agento11y, OpenLIT, coding.sh) validate the gap but do not close it. OSS tools cover execution tracing within a single developer session; none provides the cross-developer team view an engineering lead needs.
- The compliance/audit angle adds a secondary monetisation vector: SOC 2 Type 2 is beginning to ask for audit trails of AI-assisted code changes. Exporting the sprint's AI sessions as evidence is a $599/month use case.

**Risks:**
- Anthropic ships "sync sessions to workspace" in Claude Code as a native feature. This is the most-wanted feature (#1 on Prompt Receipts for Claude Code) and will come.
- The daemon installation friction (requires each developer to install) is a real adoption barrier. Without team-wide adoption, the cross-team view is incomplete.
- OSS tools may commoditise the single-developer execution-tracing layer faster than expected; the team-collaboration differentiator needs to be proven quickly.

**Verdict:** Worth pursuing specifically as the multi-vendor session management layer. Do not build a single-vendor observability tool. The moat is the cross-vendor timeline; the kill is a multi-vendor solution from one vendor, which no vendor will build.

### The Pitch
**Problem:** Engineering teams deploying AI coding agents (Claude Code, OpenAI Codex, Cursor) have no shared record of what the agent did. Sessions live in `~/.claude/projects/` on individual laptops. When a codebase regression appears three days after a sprint, there is no audit trail explaining which AI session introduced the change. When a developer hands a task to a teammate, the new engineer has no way to see the agent's reasoning or the files it touched. The community built 4 session management tools in a single week (November 2026) and four agent observability tools launched on December 16–17, 2026 — both are signs of the same unsatisfied demand. The observability tools (AgentPlay, agento11y, OpenLIT, coding.sh) address execution tracing within a single developer session; none provides the cross-developer team view an engineering lead needs.

**Solution:** AgentLens installs as a lightweight daemon on each developer's machine (macOS and Linux, no root required) that reads AI coding agent session files and hooks in real time and streams events to a team workspace. The team workspace shows the sprint timeline: which sessions ran, which files they touched, what commands were executed, and the AI prompts that led to each change. Sessions are shareable via URL — a developer can hand off a session URL to a teammate who opens the replay and picks up the agent's context. Engineering leads see which files have been AI-touched most this sprint and get Slack notifications when a session's file-change footprint overlaps with a known high-risk module.

**Target customer:** Engineering lead or CTO at a 10–50 person software company using at least two of Claude Code, Codex, or Cursor in production workflows. The specific beachhead is engineering leads at multi-vendor AI tool shops — teams that use Claude Code AND Codex (or Cursor), because those teams will never get a unified view from any single vendor. Buyer: engineering lead or CTO. Users: entire engineering team.

**Why now:** AI coding agents are in every serious engineering team's stack in December 2026. 4 community session management tools in one week (November 2026) signal the demand. 4 OSS agent observability tools launched December 16–17, 2026 validate the gap. The team-layer product — shared visibility across developers and sessions — is structurally absent.

**Why they buy without being sold to:** An engineering lead who cannot explain a Friday afternoon regression drops the last 10 AI sessions from the sprint into AgentLens, sees the exact Claude Code session that deleted a utility function without updating 3 callers, and installs it for the team before Monday.

**Revenue model:** $249/month (up to 15 engineers, 90-day session history, Claude Code + Codex). $449/month (up to 40 engineers, all major agents, Slack integration, session export). $699/month (unlimited engineers, compliance-grade audit log, API, session retention policy). Annual −2 months. Free tier: 1 engineer, 7-day history, read-only. No session content is stored server-side by default; only metadata and change maps.

**Unfair advantage:** No single vendor will ship a cross-vendor session viewer. The multi-vendor view is permanently unclaimed territory. The session capture format becomes a standard; each integrated agent (Claude Code, Codex, Cursor, Continue) adds team-switching moat.

### Solo Build Plan
1. Weeks 1–3: Claude Code session file reader (`~/.claude/projects/*` on macOS and Linux); metadata capture (files touched, commands, model, timestamps); a team workspace server-side. Ship free tier immediately.
2. Weeks 4–5: Web UI: session timeline, file-change footprint, search by file or command. Session sharing via URL.
3. Weeks 6–7: Codex session reader (`.openai_codex/` directory); file-overlap alert for high-risk modules configured by the engineering lead.
4. Weeks 8–9: Stripe billing; Slack notification when a session touches a configured module; team invite.
5. Weeks 10–12: Pilot 8 engineering teams through the AI coding tools developer community (HN "Show HN", r/LocalLLaMA, X/Twitter AI dev community). First 30 customers free.

### Critic's Assessment
**Rating:** 7/10 | **Last critique:** 2026-12-18
**Strongest part:** No single AI coding vendor will ship a cross-vendor session viewer. The multi-vendor timeline is permanently unclaimed territory that the prisoner's dilemma between vendors protects indefinitely.
**Open question:** Does Anthropic ship native "sync Claude Code sessions to team workspace" before AgentLens reaches 50 paying customers?

---

## #10 — ChurnDetect  ·  66/100  ·  DECLINED
First added: 2026-07-31 | Last updated: 2026-12-18 | Score delta this week: −5

> Find the customers about to leave — 90 days before they tell you — from the support tickets they are already sending.

### Score Breakdown
- Solo Buildability:   15/20  (unchanged)
- Value Clarity:       17/20  (unchanged — retrospective demo still self-closing; seeing your own churned account's 90-day pattern closes the trial)
- Market Timing:       10/20  (down from 12 — Aurea "Churn Detector" (SoftwareOne Marketplace) is a named product that "analyzes Zendesk support ticket data to identify customer accounts at risk of churning" and "continuously reviews Zendesk ticket patterns." Bluenose Analytics (December 13, 2026) lists 7 churn prediction tools with Zendesk integration. The category is validating from the top, with enterprise-channel products now named. The mid-market self-serve layer remains unbuilt but the competitive pressure is rising.)
- B2B Monetisation:    15/20  (unchanged)
- Pull Factor:         9/20  (down from 12 — comparison against 3–4 tools now required; the retrospective demo still works but discovery is harder when 7 tools are listed in a category guide published December 13, 2026)

**Strengths:**
- Aurea Churn Detector is on SoftwareOne Marketplace — an enterprise IT procurement channel. A VP CS at a 25-person SaaS company does not shop on SoftwareOne. The self-serve subscription at $199/month is structurally different from the enterprise channel.
- Zendesk QA Spotlight (included in advanced QA plans, not in the core $89/agent/month plan) catches the explicit "I want to cancel" sentence at the conversation level. The 90-day account-level pattern across 6 months of tickets fires before that sentence appears. These are different detection layers.
- Oneprofile requires joining Zendesk with a product database and billing data — a 2–3 day data pipeline build before the first score appears. ChurnDetect requires only Zendesk OAuth.

**Risks:**
- Zendesk can roll Spotlight flags up to the Organisation object. That is the kill condition and remains the single largest threat.
- Support text is customer PII. Consent and retention have to be explicit.
- The Bluenose Analytics December 2026 category guide lists Aurea, Vitally, ChurnZero, Planhat, Zendesk, Isara, and Oneprofile. Category awareness is rising — a solo founder needs to establish a clear position within that list.

**Verdict:** Still worth pursuing. The specific position is the self-serve, ticket-only, 90-day account-level pattern detection for the $1M–$15M ARR B2B SaaS team without a CS platform or a data warehouse. Do not claim "Zendesk cannot see churn" — Spotlight can. Claim "Spotlight sees the sentence; ChurnDetect sees the account trend that arrives 90 days before the sentence."

### The Pitch
**Problem:** B2B SaaS companies discover customer churn risk almost exclusively at renewal time, when the decision is already made. The warning signals — repeated unresolved issues, competitor mentions, escalating frustration, feature-gap language — are buried in the support inbox. Aurea's Churn Detector (SoftwareOne Marketplace enterprise channel) now flags ticket-pattern risk in Zendesk, but it is not a self-serve subscription. Zendesk QA Spotlight catches the sentence "I want to cancel" at the conversation level — the signal that is already too late. Oneprofile builds a churn risk score from Zendesk + product usage + billing data, but requires a 2–3 day data pipeline build before the first score appears. For the VP CS at a 25-person SaaS company without Gainsight, ChurnZero, or a data team, none of these is the product.

**Solution:** ChurnDetect connects to Zendesk or Intercom via OAuth in 15 minutes. It reads the past 6 months of tickets and rolls threads up to the account: souring tone across threads, the same unresolved problem resurfacing, feature-gap language, competitor mentions, and declining reply speed. The weekly Slack digest is a list of accounts with the evidence threads, ordered by risk. The first score appears before you finish configuring the second screen. No product usage data, no billing data, no data warehouse, no SQL.

**Target customer:** Customer success manager or VP CS at a 10–150 person B2B SaaS company with 100+ accounts, on Zendesk or Intercom, running $1M–$15M ARR, without Gainsight, ChurnZero, or a CS ops team large enough to build an Oneprofile pipeline. Buyer: VP CS or CRO. Users: the CS team.

**Why now:** Enterprise-channel products (Aurea, Vitally, Gainsight) are validating the category from the top down. The self-serve mid-market layer for the company without a data team is still unbuilt at $199/month. Zendesk QA Spotlight (catching explicit cancellation language) answers the conversation-level question; it does not answer "which account has been deteriorating for 90 days."

**Why they buy without being sold to:** A VP CS who lost a $30K renewal last month runs the retrospective. They see that the account sent 6 tickets about the same feature gap, each shorter and colder than the last, over 90 days before the cancel email. They buy before the next renewal cycle.

**Revenue model:** $199/month (up to 500 accounts + Zendesk). $349/month (unlimited accounts + Intercom/Zendesk + Slack alerts). $599/month (API + custom risk taxonomy + retrospective export pack). 14-day free trial starting from a retrospective on the 3 worst churned accounts from the last 6 months — the specific hook that closes the trial. Annual −2 months.

**Unfair advantage:** The retrospective on a just-churned account is the demo that closes itself. The historical pattern that fires before Spotlight fires is the product's reason to exist alongside Zendesk. Aurea is an enterprise-channel product; a self-serve $199/month subscription is structurally a different product for a different buyer.

### Solo Build Plan
1. Weeks 1–3: Zendesk OAuth; 6-month ticket ingest; thread-level tone classification (souring, stagnant, escalating).
2. Weeks 4–5: Account rollup; weekly Slack digest with evidence links from the worst 10 accounts ordered by risk delta.
3. Weeks 6–7: Intercom connector; custom risk taxonomy for SaaS-specific patterns (competitor mentions, pricing objections, feature-gap language).
4. Weeks 8–9: Stripe; retrospective on the 3 worst churned accounts as the trial mode; consent flow.
5. Weeks 10–12: Pilot 8 CS leads through CS-leader Slack communities and ChurnFighters community.

### Critic's Assessment
**Round 1:** Aurea's distribution is SoftwareOne Marketplace (enterprise IT procurement). A VP CS at a 25-person SaaS company does not use SoftwareOne. The self-serve $199/month position is structurally different. The 90-day account trend vs. Spotlight's per-conversation detection is the technical moat. The Bluenose Analytics guide (December 2026) is evidence the category is real but also evidence discovery is getting harder. Rating: 7/10.
**Round 2:** The retrospective-as-trial is the strongest hook. "Run it on your 3 worst churned accounts" closes the trial without a sales call. The specific positioning — ticket-only, self-serve, 90-day account trend, $1M–$15M ARR — is narrow enough to own and large enough to build a business. The kill is Zendesk attaching Spotlight to the Organisation object, not a new entrant. Rating: 7/10.
**Rating:** 7/10 | **Last critique:** 2026-12-18
**Strongest part:** Spotlight answered the keyword. It did not answer "which account, 90 days ago." Aurea is an enterprise-channel product; the self-serve mid-market layer is structurally different.
**Open question:** Will Zendesk attach Spotlight churn flags to the Organisation object in its next QA tier update?

---
