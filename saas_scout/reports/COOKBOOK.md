# SaaS Opportunity Cookbook
Last updated: 2026-12-25 | Entries: 10/10

> R9 note: A named, priced product kills an idea. Free checklists and enterprise quote-only suites narrow an idea; they do not automatically kill a different buyer. Every entry below is a solo build, a B2B price inside $100–$1,000/month, and a job you can explain in one sentence. None of them is legal advice.
>
> R22 note (2026-12-25): LicenseStack KILLED (LicenseRoadmap, LicensedTrades, LicenseOS, LicenseReq all live at similar price points). HireNotice surges +6 — IDHR republished Subpart J rules December 18, 2026, exactly 7 days ago. BotDuty +2 — Colorado duties begin January 1, 2027. Three new entries: AgentScope (AI agent governance for mid-market), BoardPackAI (board deck automation), FuneralOps (funeral home operations SaaS).

---

## #1 — HireNotice  ·  77/100  ·  IMPROVED
First added: 2026-09-23 | Last updated: 2026-12-25 | Score delta this week: +6

> Turn your AI hiring tool list into a compliant Illinois notice and a register that updates itself every time the list changes — not a frozen PDF you forgot about.

### Score Breakdown
- Solo Buildability:   16/20  (tool register, notice generator with 6 statutory fields, version history, 3-year retention export — focused CRUD product)
- Value Clarity:       16/20  (up from 14 — IDHR now defines exact notice fields: developer, product name, decisions influenced, purpose, data categories, positions, contact person. Ambiguity removed.)
- Market Timing:       18/20  (up from 15 — IDHR republished Subpart J on December 18, 2026. Comments close February 1, 2027. December = handbook season. Duty has been live since January 1, 2026. Three flat-fee template competitors validate demand without touching the register model.)
- B2B Monetisation:    15/20  (up from 14 — HireCompliant at $299 one-time validates willingness to pay. Register model clearly commands a subscription that templates cannot.)
- Pull Factor:         12/20  (employment-counsel referral network confirmed as zero-CAC distribution channel)

**Strengths:**
- IDHR's December 18, 2026 rules define exactly what a notice must say. The product is no longer speculative — it is the form.
- Three competitors (AI Hiring Notice Kit $49, Bracton $49, HireCompliant $299) are all one-time template generators. None maintains a register, tracks which tools are deployed, or regenerates the notice when the tool list changes. That is the subscription.
- Statute has been in force since January 1, 2026. Any employer with AI in hiring is already in violation if they have no documented notice. December handbook season is when HR leads are cleaning this up.

**Risks:**
- An ATS platform (Greenhouse, Lever, Workday) shipping native AI notice management would own the channel. Any ATS integration with AI must address this duty.
- IDHR's rules are proposed — not final until after the February 1, 2027 comment period. The product must flag which fields are statutory vs proposed, and regenerate notices once rules are final.
- Multi-state expansion (Colorado AI hiring notice, DC, MD) could dilute focus. Ship Illinois first, one state at a time.

**Verdict:** This is the moment. IDHR's December 18 republication triggers the exact demand peak the cookbook has been waiting for since June 2026. Build the register, not another template.

### The Pitch
**Problem:** An Illinois employer that uses an AI resume screen, an AI interview scorer, or an AI-assisted performance tool has had a notice duty since January 1, 2026. Failing to notify is itself a civil rights violation — independent of whether the tool discriminates. IDHR's first proposed rules were withdrawn in June 2026, leaving employers in a format vacuum for six months. On December 18, 2026, IDHR republished revised rules with a comment period closing February 1, 2027. The rules name six required fields: the AI developer and product, the employment decision it influences, its purpose and data categories, the positions it covers, and a contact person for accommodations. Three competitors sell a $49–$299 one-time template that generates a notice. None of them track which AI tools the employer is currently running, regenerate the notice when a tool is turned on or retired, or keep a dated version history the employer can produce at an IDHR inquiry.

**Solution:** HireNotice is the register. Each AI tool is a row: developer, product, decision influenced, data categories, positions covered, date turned on. The notice is generated from that row using the current statutory fields, with a banner that Subpart J is proposed pending February 1, 2027 comments. When a tool is added or retired, the notice regenerates. When IDHR finalises the rules, the template updates and the existing notices gain a "needs regeneration" flag. Export is a PDF pack: notice, tool list, version history, delivery log. The employer hands that to counsel or the IDHR, not a folder of old screenshots.

**Target customer:** HR lead, employment counsel's client, or compliance officer at a 25–300 person Illinois employer that has at least one AI tool touching hiring, promotion, or discipline. Second beachhead: multi-state employer with Illinois employees. Buyer: HR director or CFO who received a "review your AI hiring notice" memo from outside counsel. User: HR coordinator who maintains the tool list.

**Why now:** IDHR published the exact notice format on December 18, 2026 — seven days ago. December is handbook season. Employment attorneys are sending "action required" memos to clients right now. Any employer who waits for final rules (after February 1, 2027) risks being unable to show that a notice was in force during the period the duty existed. Three flat-fee template products confirm that employers will pay; the register model is the upgrade.

**Why they buy without being sold to:** An HR lead who gets an IDHR inquiry letter asks "where is the notice, and which tools does it cover?" The answer is either a dated HireNotice export or a stressful week reconstructing tool lists from vendor invoices. After the first inquiry letter, the employer buys.

**Revenue model:** $149/mo (1 entity, 10 AI tools, notice versions, 3-year retention export). $299/mo (3 entities, vendor-question questionnaire, handbook-clause export, multi-location). $499/mo (counsel seat, unlimited entities, delivery log API). Annual −2 months. 14-day trial starting from a pasted list of HR tools. Every screen labels the product a documentation tool, not legal advice.

**Unfair advantage:** The product is the change log, not the essay. A flat-fee template generator produces one frozen document. HireNotice produces a versioned register that is current on the day the regulator asks. No employment attorney will rebuild that register for $149/month.

### Solo Build Plan
1. Weeks 1–2: Tool register (6 statutory fields per row); notice generator that assembles the current row values into a plain-language paragraph tied to the December 18 proposed rule text; IDHR-proposed banner.
2. Weeks 3–4: Version history when a tool is added, modified, or retired; PDF export of current notice with tool list and version log.
3. Weeks 5–6: Delivery log (email, handbook upload, job posting link) so the employer can show timing. Handbook-clause snippet export.
4. Weeks 7–8: Stripe; multi-entity seat; "needs regeneration" flag when rules change.
5. Weeks 9–12: Pilot 5 Illinois HR leads via employment-counsel referrals. Update notice template within 72 hours of IDHR finalising Subpart J.

### Critic's Assessment

**Pass 1:** Flat-fee competitors ($49–$299) could train buyers to expect a one-time purchase. The subscription needs to demonstrate ongoing value clearly — specifically, that the register must be maintained and updated as AI tools are onboarded or retired. The notice is not a one-time event; it is a living record.

**Pass 2:** After tightening: the register/subscription distinction is now explicit in every screen. The kill condition (ATS shipping native AI notice) is real but requires ATS vendors to build a workflow their product teams are not currently focused on. The proposed-vs-final rule banner is the safest possible position — the product ships today, updates the day the rule is final, and never claims to be legal advice. The multi-state roadmap (Colorado, DC) is the expansion story once Illinois is proven.

**Rating:** 8/10 | **Last critique:** 2026-12-25
**Strongest part:** IDHR's December 18 republication is a verifiable date that makes the market timing claim irrefutable. Competitors solve the template. The register solves the ongoing duty.
**Open question:** Will an ATS platform (Greenhouse, Lever) ship built-in AI notice management before HireNotice has 25 paying Illinois employers?

---

## #2 — IntegShield  ·  77/100  ·  IMPROVED
First added: 2026-12-18 | Last updated: 2026-12-25 | Score delta this week: +1

> Turn your AI integration architecture into a completed security questionnaire, a DPA library, and an enterprise-ready trust pack — before the deal dies in legal.

### Score Breakdown
- Solo Buildability:   16/20  (architecture intake form → questionnaire-answer generator → DPA template library → PDF trust pack. No real-time monitoring required for MVP.)
- Value Clarity:       15/20  (the buyer's moment is a stalled enterprise deal with unanswered DPA questions. ROI is "unblock the deal." Brief framing required — most buyers haven't named this problem yet.)
- Market Timing:       19/20  (up from 18 — December 2026 Agentic Integrations Report N=600 provides second independent confirmation: 68% of B2B SaaS have lost or delayed enterprise deals due to AI integration security concerns. Custom DPAs required by 48.5%, data residency by 45.3%, pen test reports by 41%, audit logs by 41%, SOC 2 by 36.3%.)
- B2B Monetisation:    16/20  (a single unblocked $50K ARR enterprise deal pays three years of a $299/mo subscription. The buyer is VP Sales who lost the deal, not just VP Engineering.)
- Pull Factor:         11/20  (B2B SaaS companies share DPA libraries in Slack security channels. "Here is what we used to close our first enterprise deal" is a natural share.)

**Strengths:**
- 68% signal is from a 400+ company survey (Agentic Integrations Report, confirmed twice across December searches). This is empirical validation, not analyst projection.
- SafeBase and Conveyor solve "answer questions from the library you already built." IntegShield solves "generate the library from your architecture."
- LLM vendor DPAs (OpenAI, Anthropic, Cohere, Google, Mistral, Groq, Bedrock, Azure OpenAI) are a data moat. Maintaining the current DPA for each vendor and generating a custom DPA addendum for each customer is a service no competitor offers at under $1,000/month.

**Risks:**
- Vanta or Drata adding an "AI integrations" module to their Trust Report is the kill condition. Watch product blogs monthly. Neither has shipped this as of December 2026.
- If the buyer is VP Sales trying to unblock a deal, the sale is easy. If the buyer is VP Engineering handling a request, the sale is slower. Target the Sales path.
- DPAs are legal documents. Must position as a template and drafting aid, not legal counsel.

**Verdict:** Hold #1 (tied at 77 with HireNotice on delta-adjusted ranking). The 68% signal is robust. The moat (LLM vendor DPA library) compounds with every new LLM vendor that launches.

### The Pitch
**Problem:** A 30-person B2B SaaS company whose product now uses OpenAI for summaries and Pinecone for RAG has a security questionnaire problem. Enterprise procurement teams require a custom data processing agreement, a data residency declaration, a pen-test report summary, detailed audit logs, and an AI-specific security questionnaire response — none of which the startup has because it assembled its AI stack over two weeks. SafeBase and Conveyor help you answer questions from a library of pre-written answers. They do not generate that library when it does not exist. The 2026 Agentic Integrations Report (N=600, December 2026) confirms: 68% of B2B SaaS companies have either lost (16.3%) or delayed (27%) or both (24.7%) an enterprise deal because of AI integration security or compliance concerns.

**Solution:** IntegShield takes an AI architecture intake (which LLMs, which vector stores, which embeddings APIs, which agentic frameworks, which data flows) and generates: a custom DPA for each vendor in the stack; a completed version of the standard enterprise AI security questionnaire (covering data residency, model training exclusions, audit log retention, incident response SLAs); a data-flow diagram the customer can use in their own Trust Report; and a plain-English "how we handle your data through AI" page for the company's security hub. The LLM vendor DPA library is maintained and versioned — when OpenAI updates its DPA, the addendum regenerates.

**Target customer:** VP Engineering or Head of AI at a 20–200 person B2B SaaS company that has shipped AI features in the past 12 months and is actively selling to enterprise customers. Buyer: VP Sales or CRO who lost the last enterprise deal to a DPA question. User: the security engineer or privacy counsel who handles questionnaires.

**Why now:** The Agentic Integrations Report confirms 68% of the market is affected — right now, in 2026. AI integrations moved from optional to table-stakes for B2B SaaS in the same 12 months that enterprise security reviews became AI-specific. SafeBase and Conveyor did not update their product for this shift because their customers are large enough to have lawyers write the DPAs. The 20–200 person company does not have that lawyer.

**Why they buy without being sold to:** A VP Sales who lost a $60K ARR deal because the security questionnaire sat unanswered for three weeks calls the VP Engineering, who runs IntegShield's intake, and two hours later has a draft DPA. The deal reopens.

**Revenue model:** $299/mo (one AI stack, full questionnaire response set, DPA library for up to 5 vendors, monthly refresh). $499/mo (unlimited vendors, pen-test summary template, data-flow diagram, Trust Report page). $799/mo (multi-product, security-hub API push, priority DPA updates). Annual −2 months. 14-day trial on one architecture intake. The LLM vendor DPA library is kept current regardless of tier.

**Unfair advantage:** The LLM vendor DPA library. Maintaining current DPAs for 15+ AI vendors (OpenAI, Anthropic, Cohere, Google, Mistral, Groq, Bedrock, Azure OpenAI, Pinecone, Weaviate, LangChain, Hugging Face, etc.) is an evergreen data moat. No solo founder is going to rebuild this for a free tier.

### Solo Build Plan
1. Weeks 1–3: Architecture intake form (LLM vendors, vector stores, data flows, training exclusion confirmation); questionnaire-answer generator for the top 8 enterprise security questions; DPA addendum for top 5 LLM vendors.
2. Weeks 4–5: PDF trust pack (questionnaire responses, vendor DPA addenda, plain-English data-handling summary).
3. Weeks 6–7: LLM vendor DPA library with version history; "DPA updated" alert when a vendor updates their DPA.
4. Weeks 8–9: Stripe; data-flow diagram (mermaid or Lucidchart export); security-hub page generator.
5. Weeks 10–12: Pilot 6 B2B SaaS teams via YC Slack, founder communities, and inbound from "AI security questionnaire" searches.

### Critic's Assessment
**Rating:** 8/10 | **Last critique:** 2026-12-25
**Strongest part:** 68% of the market is affected and the signal is empirical (N=600+). The LLM vendor DPA library is a moat that gets stronger with every new vendor that launches.
**Open question:** Does Vanta or Drata add an "AI integrations" module to their Trust Report in Q1 2027, making IntegShield a feature rather than a product?

---

## #3 — AgentScope  ·  76/100  ·  NEW
First added: 2026-12-25 | Last updated: 2026-12-25 | Score delta this week: —

> Know exactly what every AI agent in your company is allowed to do — before the wrong one does it.

### Score Breakdown
- Solo Buildability:   16/20  (AI tool inventory, permission rule builder, policy template generator, incident log — focused CRUD product with an AI layer for policy drafting. Well-defined 3-month MVP.)
- Value Clarity:       15/20  (47% of companies cite "defining what agents are allowed to do" as a top blocker. The ROI is "prevent the incident before it happens" — requires brief framing but the buyer recognises the problem immediately.)
- Market Timing:       17/20  (Agentic Integrations Report December 2026 N=600: 47% cite permission governance as top blocker; 50% of enterprise agents operate in disconnected silos; MuleSoft/Salesforce 2026: 86% of IT leaders say agents add more complexity than value without proper governance. Mintive and Archestra serve enterprise only — no sub-$1,000/mo product exists.)
- B2B Monetisation:    15/20  ($299–$599/mo for a company that has deployed 3+ AI agents in production. Compliance and audit framing helps. GDPR, EU AI Act, SOC 2 all require inventory of automated decision systems.)
- Pull Factor:         13/20  (CTOs and engineering leads share governance tools on LinkedIn and Hacker News. Free tier creates PLG. The "AI agent inventory" is a shareable artefact — teams screenshot it.)

**Strengths:**
- 47% cite this exact problem as their top blocker (Agentic Integrations Report, N=600, December 2026). The demand is validated by survey data, not anecdote.
- Mintive ($11M raised, Oct 2026) and Archestra ($10M raised, Jun 2026) serve Fortune 500 / enterprise with Kubernetes deployments and SSO. There is no self-serve product under $1,000/mo for a 15–100 person company that has deployed 3 agents and needs to know what they can do.
- EU AI Act Article 22 (automated decisions) and GDPR require an inventory of AI systems. The register already exists — it just has no tool.

**Risks:**
- Mintive or Archestra shipping a free or $299/mo self-serve tier is the kill condition. Mintive is growing fast and explicitly enterprise-focused, but product scope can expand.
- "Shadow AI" — teams will deploy agents without telling the platform. The inventory is only as good as the enforcement. The product must be paired with an onboarding workflow that surfaces undocumented agents.
- The compliance angle (GDPR, EU AI Act, SOC 2) is the strongest hook but can slow the sales cycle if the buyer is legal rather than engineering.

**Verdict:** Strong entry. The 47% survey signal is empirical. The enterprise-only competitive landscape leaves a clear gap for 15–100 person companies. Build before Mintive's Series B includes a self-serve tier.

### The Pitch
**Problem:** A 40-person B2B SaaS company has deployed six AI agents in the last eight months: a customer-support triage agent, a lead-scoring agent, a documentation writer, two internal coding agents, and a contract-review agent. Nobody wrote down what each one is allowed to do. The support agent can read customer tickets and write replies. It cannot book refunds or close accounts. The lead-scoring agent can read CRM data. It cannot update deal stages. These distinctions exist in someone's head. When the support agent misroutes a refund request, the response is a Slack thread and a Jira ticket. The 2026 Agentic Integrations Report (N=600) finds that 47% of B2B SaaS companies cite "defining what agents are allowed to do" as a top blocker to AI agent scale-up. MuleSoft (N=1,050 IT leaders) finds that 50% of enterprise agents operate in disconnected silos without shared context, and 86% of IT leaders believe agents will add more complexity than value unless governance is in place.

**Solution:** AgentScope is the agent inventory and permission register. Each agent has a card: what it can read, what it can write, what it can initiate, and what it must escalate to a human. Permission cards are generated from a brief intake, not written from scratch. When an agent exceeds its card, the incident is logged with a timestamp and a "policy drift" flag. The register exports as a PDF policy document the security team can attach to a SOC 2 or EU AI Act Article 22 response. It does not replace MCP gateway infrastructure — it documents what the gateway should enforce.

**Target customer:** Engineering lead or CTO at a 15–150 person engineering-led B2B SaaS company that has 3 or more AI agents in production, beta, or development. Buyer: CTO or Head of Engineering who was asked by the security team "what do your agents have access to?" User: the engineers who built the agents and the security/compliance lead who reviews the inventory.

**Why now:** The 2026 Agentic Integrations Report dropped this month (December 2026) with N=600 and confirms 47% are blocked on this exact problem. 63.6% of B2B SaaS companies already have agents in production. The EU AI Act's Article 22 automated-decision requirements and GDPR's AI-system inventory obligations create a compliance hook that makes the register non-optional for EU-selling companies. Mintive and Archestra have both raised $10M+ for enterprise solutions that require Kubernetes and enterprise contracts. The 15–150 person team has no tool.

**Why they buy without being sold to:** A security engineer who gets an SOC 2 assessor's question — "enumerate your AI agents and their data access scope" — opens AgentScope, runs the intake for each agent, and produces the register in an afternoon rather than a two-week documentation sprint.

**Revenue model:** $299/mo (up to 10 agents, permission cards, incident log, PDF export). $499/mo (unlimited agents, EU AI Act Annex IV readiness section, SOC 2 exhibit template, Slack incident alert). $799/mo (team seats, API for CI/CD permission-change detection, quarterly review workflow). Annual −2 months. Free tier: audit of one agent with the full permission card and no export (lead-generation entry point).

**Unfair advantage:** The free one-agent audit is the demo. When a CTO runs their lead-scoring agent through the intake, the resulting permission card surfaces two data-access gaps they did not know about. That five-minute experience converts better than any landing-page copy.

### Solo Build Plan
1. Weeks 1–2: Agent intake form (agent name, trigger, read-access list, write-access list, escalation threshold); permission card generator using a plain-language template; incident log (agent ID, action taken, card-allowed/not-allowed flag, timestamp).
2. Weeks 3–4: PDF export of full agent inventory; "policy drift" flag when an agent action is logged outside its card; free-tier one-agent audit.
3. Weeks 5–6: EU AI Act Article 22 / GDPR automated-decisions inventory section; SOC 2 exhibit template for "AI systems in scope."
4. Weeks 7–8: Stripe; Slack alert on policy-drift events; CI/CD webhook so a PR that modifies agent tool calls triggers a "card review required" flag.
5. Weeks 9–12: Pilot 6 engineering-led SaaS teams via engineering Slack communities and inbound from "AI agent governance" or "SOC 2 AI inventory" searches.

### Critic's Assessment

**Pass 1:** Is "permission register" too close to what MCP gateway logging already does? The distinction must be explicit: MCP logs what happened; AgentScope documents what is supposed to happen, and flags the gap. Teams need both but most will buy the monitoring before the policy — so lead with the free audit to show the gap.

Pass 1 noted: pricing may be high for a documentation product. $299/mo for a register is defensible only if the register actively blocks or alerts on policy drift. The incident log and Slack alert at $499 tier is the real value anchor.

**Pass 2:** After tightening: the free one-agent audit resolves the discovery problem. The incident log at tier 1 means the product acts as well as documents. The kill condition (Mintive free tier) is the main risk. Mitigation: build the EU AI Act and SOC 2 exhibit sections that enterprise MCP gateway tools don't offer — those are the moat.

**Rating:** 8/10 | **Last critique:** 2026-12-25
**Strongest part:** The 47% survey signal is from N=600 published December 2026 — fresh, empirical, and naming the exact problem this product solves.
**Open question:** Does Mintive's Series B include a self-serve $299/mo tier before AgentScope reaches 20 paying customers?

---

## #4 — BotDuty  ·  74/100  ·  IMPROVED
First added: 2026-09-23 | Last updated: 2026-12-25 | Score delta this week: +2

> Count crisis referrals, store the protocol version, and produce the attorney general report. Do not build the detector.

### Score Breakdown
- Solo Buildability:   14/20  (counter, protocol log, disclosure counter, annual export — no classifier or ML required)
- Value Clarity:       16/20  (up from 15 — BotNotice now confirms the disclosure notice is a simple, distinct product. BotDuty's moat is exactly the remaining scope: counter + protocol log + AG report shell. The pitch is tighter.)
- Market Timing:       19/20  (up from 18 — Colorado HB 26-1263 operator duties begin January 1, 2027. Today is December 25, 2026. Seven days from obligation. First AG report due July 1, 2027. Commerce and customer-service bots are explicitly excluded in the statutory text, clarifying who the buyer is.)
- B2B Monetisation:    14/20  (companion-chatbot and consumer AI market is thin but the obligation is real for every company in scope. The report shell justifies a subscription that a Zapier automation does not.)
- Pull Factor:         11/20  (AI-product counsel shares compliance tools; companion-chatbot founder communities share what they did to meet the Colorado deadline)

**Strengths:**
- Statutory text confirmed: commerce and customer-service bots excluded. Scope is specifically public conversational AI services — companion apps, tutors, general-purpose chatbots. This clarifies the buyer and reduces the addressable-market ambiguity.
- BotNotice (botnotice.app) covers the AI disclosure notice requirement. It does not cover the crisis-referral counter, the protocol-version log, or the annual AG report. BotDuty's scope is the remaining obligations.
- The AG's extra report metrics are still unspecified. A shell with an empty "AG metrics" section that gains a field when the AG publishes specs is the product — a frozen PDF is not.

**Risks:**
- The set of companies genuinely in scope (not commerce bots, not B2B-only bots) may be small. Focus distribution on AI-product counsel, not broad marketing.
- Confirm the Colorado act was not referred or enjoined before treating January 1, 2027 as certain. As of December 25, 2026, no injunction has been reported.
- Do not sell this as a classifier or safety tool. The product refuses the dangerous half of the statute.

**Verdict:** Worth pursuing as the count, the protocol log, and the report shell. Timing is now better than it has ever been — seven days from the obligation date.

### The Pitch
**Problem:** A company offering a public conversational AI product — a companion chatbot, an AI tutor, a general-purpose assistant — has a 2027 paperwork problem in Colorado. Colorado HB 26-1263, effective January 1, 2027, requires disclosure that the user is talking to AI, an age-estimation workflow, a written crisis-referral protocol for self-harm prompts, and an annual report to the attorney general starting July 1, 2027: how many crisis referrals were issued, the protocol version in force each week, and additional metrics the AG has not yet specified. Washington HB 2225 requires the protocol and prior-year referral count on the operator's own website. BotNotice covers the disclosure notice. The counter, the protocol log, and the AG report shell are still unserved.

**Solution:** BotDuty is the operator's log. A protocol version is stored with a date. A referral event increments a counter and stores the protocol version, not the user's name or transcript. Disclosure events (start-of-conversation, Washington's repeat interval) are counted the same way. The Colorado export is the report with the statutory buckets and an empty bucket for metrics the AG has not named. The Washington export is a page the operator publishes. Nothing in the product decides whether a message was a crisis.

**Target customer:** Founder or compliance counsel at a company that operates a public conversational AI service aimed at consumers — a companion product, an AI tutor, a general-purpose chatbot. Not a clinic. Not a customer-service bot (explicitly excluded in the statutory text).

**Why now:** The duties start January 1, 2027. The first AG report is due July 1, 2027. The metric list is explicitly unfinished — a shell that gains a field when the AG publishes specs is the product. Any operator who has not set up the counter is seven days from violation.

**Why they buy without being sold to:** Counsel asks for the 2026 referral count and the protocol version that was in force that week. The answer is either in the log or in a search of production transcripts the company should not be exporting. That gap is BotDuty.

**Revenue model:** $199/mo (one bot, counter, protocol versions, both exports). $399/mo (several bots, age-estimation attestation log, counsel seat). Annual −2 months. 14-day trial on a CSV of referral events the customer already counted by hand. No transcript upload.

**Unfair advantage:** The product refuses the dangerous half of the statute. Incumbents that sell AI watermarking, content classifiers, or safety gateways are not filing this AG report.

### Solo Build Plan
1. Weeks 1–2: Protocol version log with a referral counter that rejects name, email, and free-text transcript fields.
2. Weeks 3–4: Colorado report export with the buckets named in the act and a clearly empty "AG metrics" section.
3. Weeks 5–6: Washington public-page export: protocol summary plus prior-year count.
4. Weeks 7–8: Stripe; disclosure-event counter for the repeat-notice rule; age-estimation attestation field.
5. Weeks 9–12: Pilot 4 operators through AI-product counsel. Do not add a classifier in the pilot.

### Critic's Assessment
**Rating:** 6/10 | **Last critique:** 2026-12-25
**Strongest part:** The deadline is seven days away. The AG has published that the extra report metrics are unset. The log can exist before the form does.
**Open question:** Is the number of companies actually in scope under HB 26-1263 (not commerce bots, not B2B tools, not developer tools) large enough to support a $199/mo product, or is it a handful of funded companion apps that will have counsel build a spreadsheet?

---

## #5 — BoardPackAI  ·  73/100  ·  NEW
First added: 2026-12-25 | Last updated: 2026-12-25 | Score delta this week: —

> Turn 52 hours of monthly board prep into 4 — by pulling the numbers from the tools your finance team already uses.

### Score Breakdown
- Solo Buildability:   11/20  (connecting financial data sources is the hard part — QBO/Xero, CRM, payroll are achievable in 3 months; the AI narrative layer is feasible; the "12-tool data model" is a 6-month build, so MVP must start with 2–3 connectors maximum)
- Value Clarity:       18/20  (52 hours/month on board prep is quantified from a 127-CFO survey published April 2026. "52 hours → 4 hours" is the most undeniable ROI in this cookbook.)
- Market Timing:       13/20  (AI makes the compilation newly feasible in 2026; Vena, Pigment, Mosaic all in this space at $20K–$100K/year; the sub-$10K/year gap for 10–60 person companies is real but competitors are moving down-market. Timing is "now possible" rather than "regulatory urgency.")
- B2B Monetisation:    16/20  ($299–$799/mo for a first VP Finance at a Series A/B company. Saving 48 hours of a finance director's time per month is trivially worth $500/mo.)
- Pull Factor:         15/20  (CFOs and finance directors share what saves them hours. LinkedIn testimonials from founders announcing "we cut board prep from 3 days to 3 hours" are the natural content flywheel.)

**Strengths:**
- 52 hours/month on board prep is validated by a 127-person survey of CFOs and COOs at Series A–C companies (lumii.one, April 2026). The pain is quantified, not estimated.
- Enterprise competitors (Vena, Pigment, Mosaic, Runway, Causal) all require implementation projects, dedicated CS onboarding, and $20K+ annual contracts. The 10–60 person company has no tool under $10K/year.
- AI makes the narrative layer newly viable: GPT-4 can reason over structured financial data and produce board-quality commentary from a template. This was not feasible at this quality level in 2024.

**Risks:**
- Build complexity: connecting QBO, Stripe, Salesforce, and three other tools is 4–6 months of real work. MVP must be ruthlessly scoped to 1–2 connectors and one board pack template.
- CFOs will not trust AI-generated numbers without a "review and approve" gate. The product must be explicit: AI drafts, human verifies. Any auto-send feature would kill trust.
- Causal ($69/mo starting tier) and Jirav are moving down-market. If either reaches $299/mo self-serve before launch, the gap closes.

**Verdict:** Strong entry with one caveat: the build plan must start narrow. QBO + Google Sheets → one board pack template is a 3-month MVP. Everything else is month 4 and later.

### The Pitch
**Problem:** The first VP Finance or CFO at a 15–60 person B2B SaaS company spends an average of 52 hours per month pulling data from 12 different tools — QBO, Stripe, Salesforce, a project-management tool, a payroll platform — and assembling it into a board deck that presents the same numbers differently depending on which export ran last. A lumii.one survey of 127 CFOs and COOs at Series A–C companies (April 2026) found that the average team spends $165,000/year on tools and 22 additional hours per month fixing integration errors between them, bringing the true annual cost of the tool stack to nearly $300,000. 94% use Excel as a core part of their financial workflow. 86% would replace their entire tool stack if switching friction were removed. For the finance director, 52 hours a month on board prep is more than a full working week, every month, spent assembling information that already exists somewhere in the business.

**Solution:** BoardPackAI connects to the two or three financial tools the company actually runs (starting with QBO or Xero plus Stripe MRR), pulls the numbers, and generates a draft board deck in the company's chosen format: summary P&L, MRR waterfall, headcount, runway, and a plain-English executive narrative written from the data. The finance director reviews and edits the numbers in a familiar interface, confirms the narrative, and exports. AI drafts. The human approves. Nothing publishes to the board without an explicit "send" action.

**Target customer:** First VP Finance or CFO at a 10–60 person B2B SaaS company that has raised a Series A or B, holds board meetings quarterly, and runs QBO or Xero as its primary financial platform. Buyer: the finance director who is currently spending two days per board meeting on data assembly. User: same person plus a finance analyst if one exists.

**Why now:** AI language models can now reason over structured financial data and produce board-quality commentary without hallucination, if the data is structured and the template is defined. This was not reliable before 2026. lumii.one's April 2026 survey quantified the pain for the first time. Enterprise solutions (Vena, Pigment) remain at $20K+ per year with implementation requirements. The gap at $3.6K–$9.6K/year has no self-serve entrant.

**Why they buy without being sold to:** A finance director who spent 48 hours on the last board pack connects QBO and Stripe to BoardPackAI, sees a draft deck populated with their actual numbers in 20 minutes, and refuses to spend two days on the next one.

**Revenue model:** $299/mo (2 connectors, quarterly board pack template, review-and-approve workflow, PDF export). $499/mo (5 connectors, Slack notification to board members, version history). $799/mo (unlimited connectors, investor portal with read-only link, custom template). Annual −2 months. 14-day trial starting from one QBO connect and one Stripe connect. No board-level auto-publish on any tier.

**Unfair advantage:** The product refuses to auto-publish. Every competitor in this space either requires a 3-month implementation (too slow) or auto-generates reports with no human gate (too risky). The "AI drafts, human approves" model is the trust moat in a market where one wrong number destroys the relationship.

### Solo Build Plan
1. Weeks 1–2: QBO connector (P&L, cash balance, burn); board-pack template (3 slides: summary financials, MRR waterfall, runway); plain-English AI narrative from the data.
2. Weeks 3–4: Stripe MRR connector (new MRR, expansion, churn, net MRR waterfall); review-and-approve interface where the finance director edits numbers before export.
3. Weeks 5–6: Google Sheets import for headcount and custom metrics not in QBO/Stripe; PDF export with company branding.
4. Weeks 7–8: Stripe billing; Xero connector as alternative to QBO; Slack notification when draft is ready for review.
5. Weeks 9–12: Pilot 5 Series A/B finance directors via founder Slack groups and accounting-partner referrals. Do not add Salesforce connector until three paying customers have confirmed the QBO+Stripe scope is sufficient.

### Critic's Assessment

**Pass 1:** 11/20 on solo buildability reflects a real risk: the QBO API, Stripe API, and an AI narrative layer are all achievable, but the "board pack" output format is high-stakes. One wrong number in a board presentation is a termination event for the VP Finance, not a support ticket. The product must have explicit "AI wrote this — verify before sending" labelling on every generated sentence.

Pass 1 noted: Causal at $69/mo starting tier is a risk. BoardPackAI must stay focused on the deck output, not planning models. Causal is a planning platform. BoardPackAI is a deck — they look similar but the buyer's job is different.

**Pass 2:** After tightening: MVP scope is 2 connectors + 1 template. The "AI drafts, human approves" framing explicitly positions BoardPackAI against both Causal (planning) and Vena/Pigment (enterprise). The 11/20 buildability score reflects that this is tight but achievable if the developer ships one connector at a time and does not try to solve the full 12-tool problem in month one.

**Rating:** 7/10 | **Last critique:** 2026-12-25
**Strongest part:** 52 hours/month is a quantified number from a 127-person survey. That is the product demo — "how long did last board prep take?" asks the sales email subject line.
**Open question:** Does Causal, Jirav, or a16z's portfolio tools company ship a self-serve $299/mo board pack product before BoardPackAI has 10 paying customers?

---

## #6 — PayClause  ·  71/100  ·  UNCHANGED
First added: 2026-09-23 | Last updated: 2026-12-25 | Score delta this week: —

> The hiring side of freelance law: a written contract, a 30-day pay cap, and a file you can hand the department of labor.

### Score Breakdown
- Solo Buildability:   16/20  (contract checklist, due-date clock, 2-year file — focused CRUD product with no ML required)
- Value Clarity:       16/20  (the statute names the fields and the cap; the product is the enforcement, not an explanation)
- Market Timing:       13/20  (Illinois Freelance Worker Protection Act amended August 21, 2026. IDOL has confirmed 24 complaints. NYC second city. No hiring-entity software product found in this week's search.)
- B2B Monetisation:    14/20  ($149–$399/mo sits next to a bookkeeper's close fee for a studio that regularly hires freelancers)
- Pull Factor:         12/20  (employment-law bloggers share the product; production-company Slack groups pass it around after the first complaint)

**Strengths:**
- 820 ILCS 193/15(b)(3) caps the pay date at 30 days after services are provided. Records must be kept 2 years. Late final pay can mean double the underpayment plus fees.
- NYC Freelance Isn't Free Act is the same shape at an $800/120-day threshold. Second city is built into the data model, not an engineering sprint.
- Search for hiring-company software still returns the statute and freelancer invoicing apps, not a clock for the Chicago agency.

**Risks:**
- The statute is not new. Timing is enforcement and ignorance, not a fresh signature. IDOL's 24 complaints confirm enforcement is live but the market educates slowly.
- IDOL publishes free model contracts. A template generator is not a business. The business is the clock and the retention file.
- Construction workers, employees, and government contracts are outside the Illinois act. Selling to the wrong buyer creates refunds and bad advice.

**Verdict:** Worth pursuing as a hiring-entity clock for Illinois agencies and studios, with NYC as the second city. Not a freelancer invoicing app, and not legal advice.

### The Pitch
**Problem:** A Chicago studio or agency that hires designers, editors, and writers on a string of $500+ engagements still sends a net-45 SOW and a shared-drive PDF. Illinois requires a written contract with the parties, an itemization, the rate, a payment date no later than 30 days after the work is provided, and the service dates — and the hiring entity must keep that contract for two years. If the date is missing, pay is due within 30 days of completion. NYC has the same 30-day default above $800 in 120 days. Finance tools remind the freelancer to chase. They do not tell the hiring company that the clause it just sent is outside the statute.

**Solution:** PayClause is the hiring company's register. A new engagement is in or out based on the dollar threshold and the 120-day lookback. The draft is blocked if the pay date is later than 30 days. Completion starts a clock. The contract, the delivery date, and the pay date stay in one file for two years, exportable if the department asks.

**Target customer:** Finance or operations lead at a 5–40 person Illinois agency, studio, or production company that regularly hires natural-person freelancers above $500. Second beachhead: same role at a New York City hiring party above $800.

**Why now:** The Illinois Department of Labor is active on complaints, and IDOL's amended August 21, 2026 enforcement language confirms this is live. This week's search still found no product for the hiring entity — only freelancer tools and law-firm checklists.

**Why they buy without being sold to:** After one freelancer complaint, or after counsel marks a net-60 template, the ops lead loads the last quarter of SOWs, sees which ones miss the cap, and pays for the clock before the next hire.

**Revenue model:** $149/mo (25 active engagements, Illinois rules). $249/mo (Illinois + NYC, 100 engagements, 2-year export). $399/mo (multi-entity, accountant seat). Annual −2 months. 14-day trial on a CSV of past contracts.

**Unfair advantage:** One buyer (the hiring entity) and two statutes with the same clock. Freelancer invoicing apps will not rebuild their product around a cap that reduces the client's ability to pay late.

### Solo Build Plan
1. Weeks 1–2: Illinois threshold calculator ($500/120 days) and contract checklist against the five required fields including the 30-day cap. Ship as a free review of one pasted SOW.
2. Weeks 3–4: Engagement file, completion date, pay-due date, overdue flag, 2-year retention.
3. Weeks 5–6: NYC $800 rules as a second ruleset on the same file.
4. Weeks 7–8: Stripe; CSV import of past contracts; export pack.
5. Weeks 9–12: Pilot 6 Illinois agencies through local production and design Slack groups.

### Critic's Assessment
**Rating:** 7/10 | **Last critique:** 2026-12-25
**Strongest part:** The statute names the fields and the cap. This week's search still found no hiring-entity product.
**Open question:** Will an Illinois agency pay monthly once the first bad template is fixed, or is this a one-week cleanup?

---

## #7 — FuneralOps  ·  71/100  ·  NEW
First added: 2026-12-25 | Last updated: 2026-12-25 | Score delta this week: —

> Every case in one place: body location, permit status, family communication, and the state form — not four different pieces of paper.

### Score Breakdown
- Solo Buildability:   15/20  (case intake, body location tracking, document checklist, state form library, family portal — well-defined CRUD product; state death certificate forms are specific but learnable from one state at a time)
- Value Clarity:       16/20  (a funeral director who lost a death certificate or missed a transport permit understands the value in ten seconds. Compliance stakes make the pitch immediate.)
- Market Timing:       14/20  (BigIdeasDB November 2026 Vertical SaaS Gap Report: 0 micro-SaaS in the funeral vertical out of Stripe-listed funeral services firms; PainPointMap October 2026 confirms "paper and generic office tools." Steady underserved market, no specific regulatory driver in 2026, but the vertical SaaS wave reaching this niche is a timing signal.)
- B2B Monetisation:    15/20  ($299–$599/mo for a funeral home handling 100–200 cases per year. Legacy software costs $3K–$15K in upfront licensing plus annual support — MRR at comparable total cost is an easy comparison.)
- Pull Factor:         11/20  (funeral directors talk at NFDA and state association conferences; supplier relationships with casket and embalming-supply distributors are the zero-CAC channel)

**Strengths:**
- BigIdeasDB November 2026 Vertical SaaS Gap Report identifies zero micro-SaaS competitors in the funeral vertical. PainPointMap independently confirms the gap. Two independent sources from the same 2026 Q4 window.
- Legacy software (Osiris, FrontRunner Professional, foresee) is expensive ($3K–$15K upfront), old, and poorly reviewed. The market is not happy with the incumbent but has not switched because switching costs are high.
- State compliance (death certificates, body-transport permits, cremation authorizations) creates a natural moat: whoever builds the state-specific form library first owns the switching cost.

**Risks:**
- Funeral directors are conservative buyers. "5 years of data stuck in the old system" is a real objection. The product must import from legacy exports (CSV at minimum) on day one.
- State forms vary significantly. Texas death certificate ≠ California death certificate. Ship one state fully before claiming national coverage.
- Distribution requires meeting funeral directors where they are — NFDA conventions, state funeral-director associations, supplier reps. This is slower than inbound SEO.

**Verdict:** Strong niche entry with a clear gap and a data moat. Ship Texas first (largest funeral home market by volume, well-documented state forms). Expand one state at a time via association distribution.

### The Pitch
**Problem:** An independent funeral home handling 150 cases per year runs every case on a combination of a whiteboard, a paper log, printed state forms, and a shared folder of PDFs. The death certificate requires information from the family, the physician, and the medical examiner — often collected by phone, written on paper, and transcribed into the state's online filing system three days later. A body-transport permit requires the county and the destination state to both be verified before the vehicle moves. A cremation authorization requires the next of kin signature and a 24-hour hold confirmation. When a funeral director is managing six active cases simultaneously, something gets written on the wrong file. BigIdeasDB's November 2026 Vertical SaaS Gap Report identifies zero micro-SaaS competitors in the funeral vertical across its entire scan of Stripe-listed funeral services firms. The industry runs on FrontRunner Professional and Osiris, both of which have interfaces from the mid-2000s, $3,000–$15,000 upfront licensing fees, and support that requires a phone call.

**Solution:** FuneralOps opens a case at first call: family name, deceased, body location, service type, assigned director. Every step has a checklist: documents needed, permits pending, signatures collected, filing status. State death certificate fields are pre-populated from the case record — the director fills gaps, not the whole form. Permit status is a flag, not a note. Family communication (arrangements, final service details, follow-up messages) is logged to the case. The case file is exportable if the state board asks.

**Target customer:** Owner-operator or funeral director at a 1–5 location independent US funeral home handling 50–300 cases per year. Buyer: the funeral home owner or director who is also the person doing all the work. Not a funeral-home chain with a dedicated IT function.

**Why now:** BigIdeasDB's November 2026 gap scan confirms the competitive vacuum. The vertical SaaS wave of 2025–2026 (applied to field service, healthcare staffing, trade contractors) has not yet reached funeral homes because the buyer doesn't identify as a software buyer. That is the opening — not because the market changed, but because no builder has arrived yet.

**Why they buy without being sold to:** A funeral director who lost a death certificate for a 10:00 AM filing logs into a free FuneralOps trial, creates a case, and sees every document slot, every permit, and every family communication in one place. The first case that does not involve a 2:00 AM phone-call search through paper files converts them to paying.

**Revenue model:** $299/mo (1 location, unlimited cases, one state's death certificate form library). $499/mo (3 locations, unlimited states, cremation-authorization workflow, family portal). $799/mo (white-label family portal, multi-director assignment, preneed case tracking). Annual −2 months. 30-day free trial with one full case. Import from CSV or PDF export (for legacy-system migration).

**Unfair advantage:** The state form library. Building the structured field mapping for Texas, California, Florida, and New York death certificates and transport permits takes 60–90 days of careful work. Any competitor who follows must do the same work. The first mover owns the library and the SEO for every state form name.

### Solo Build Plan
1. Weeks 1–3: Case intake (deceased info, family contact, body location, service type, assigned director); permit checklist (transport permit, cremation authorization, death certificate fields); Texas death certificate form library with pre-populated fields.
2. Weeks 4–5: Document checklist per case type (burial vs cremation); case status board (pending/in-progress/filed/closed).
3. Weeks 6–7: Family communication log (phone call, email, in-person — time-stamped, case-linked); PDF case export.
4. Weeks 8–9: Stripe; California death certificate form library; CSV import from legacy-system exports.
5. Weeks 10–12: Pilot 6 Texas funeral homes via Texas Funeral Directors Association member list or supplier-rep introductions. Do not add a second state until three paying customers have confirmed the Texas scope is complete.

### Critic's Assessment

**Pass 1:** State form complexity is real but manageable one state at a time. The bigger risk is buyer conservatism — funeral directors who have used FrontRunner for 15 years will not switch unless the demo makes them feel that the old system is dangerous, not just inconvenient. The pitch must lead with a lost-document or missed-permit story, not a feature list.

Pass 1 noted: pricing is competitive with legacy ($3K–$15K upfront → comparable MRR at $299–$799/mo). The comparison should be explicit in the sales conversation.

**Pass 2:** After tightening: Texas-first MVP with one complete state form library is achievable in 3 months. The distribution strategy (Texas Funeral Directors Association, supplier-rep introductions) is specific and zero-cost. The kill condition (Osiris or FrontRunner Professional launching a modern cloud version) is real but legacy software vendors rarely move fast.

**Rating:** 7/10 | **Last critique:** 2026-12-25
**Strongest part:** Two independent 2026 sources confirm zero micro-SaaS competition. The state form library is a moat that takes 60–90 days to build and compounds with every state added.
**Open question:** Will a well-funded vertical SaaS company (funded by NFDA or a funeral-supply distributor) enter the market in 2027 before FuneralOps has 20 paying homes?

---

## #8 — RuleFlow  ·  70/100  ·  UNCHANGED
First added: 2026-08-16 | Last updated: 2026-12-25 | Score delta this week: —

> New federal rules become a checklist and an evidence folder — not another unread PDF in Slack.

### Score Breakdown
- Solo Buildability:   13/20  (obligation feed plus Jira/Asana plus an evidence ZIP — achievable but requires reliable Federal Register parsing)
- Value Clarity:       16/20  (after a consent order or a nasty exam, the CCO's pain is self-evident)
- Market Timing:       13/20  (Cardamon still custom-quote only as of December 2026 search. FRTracker remains a research tool. CompliSolv $1,200/mo for community banks is the only public-price alternative.)
- B2B Monetisation:    17/20  ($399–799 vs a sales-led global library serving Tier-1 banks)
- Pull Factor:         11/20  (compliance conferences and CCO Slack groups, not a viral loop)

**Strengths:**
- FRTracker extracts sourced obligations. It does not assign an owner, a due date, or an evidence slot.
- Cardamon does the workflow job and still has no public price, no free trial, and a 60-jurisdiction story written for banks and multi-market fintechs. A four-person community-bank team is not that buyer.
- Traceable quotes back to the Federal Register are what a small exam team can defend.

**Risks:**
- Cardamon or FRTracker adding a self-serve "send to Jira" tier is the kill.
- A wrong obligation map is a liability. The product is monitoring, not advice.
- The count of 20–200 person fintech lenders is smaller than the pitch sounds.

**Verdict:** Still worth pursuing as the self-serve US-only evidence folder. Do not claim "nobody sends regs to Jira" — Cardamon does. Claim the public price and the one-agency-family exam pack.

### The Pitch
**Problem:** A four-person compliance team at a community bank or fintech lender tracks Federal Register changes in a shared spreadsheet and a Slack channel of PDFs. CUBE and Ascent sell this to Tier-1 banks. Cardamon extracts obligations and opens Jira tickets — by custom quote, for firms watching 60+ jurisdictions. FRTracker extracts obligations from primary text and shows evidence hashes — and it is still a research tool. When a final rule drops, nobody owns the checklist, and the exam asks for evidence that does not exist.

**Solution:** RuleFlow turns each relevant obligation into a task with an owner, a due date, and an evidence slot. It watches the agencies you care about, diffs proposed vs final, and opens Asana/Jira items mapped to the source passage. At exam time you export a folder: rule, obligation, who did what, attached proof.

**Target customer:** CCO or compliance analyst at a 20–200 person US fintech lender, community bank, or payments firm. Buyer: CCO or General Counsel. Users: the 2–6 people who currently paste Federal Register links into Slack.

**Why now:** The workflow layer exists at enterprise quote. The open primitive (FRTracker) still has not grown a task system. A four-person team needs one agency family, a public price, and an evidence folder.

**Why they buy without being sold to:** After a consent order or a nasty Federal Register notice, the CCO pastes last month's spreadsheet into RuleFlow, sees three missed effective dates, and refuses to go back to Slack PDFs.

**Revenue model:** $399/mo (1 agency family, 10 users). $599/mo (3 families, Jira/Asana sync). $799/mo (unlimited, evidence vault, SSO). Annual −2 months. 14-day trial on a saved agency watchlist.

**Unfair advantage:** Obligation, task, and evidence for one vertical (US fintech lending/community banks), with citations back to primary text, at a price a four-person team can expense.

### Solo Build Plan
1. Weeks 1–3: Ingest daily Federal Register deltas; agency watchlist; obligation cards with source quotes.
2. Weeks 4–5: Task export to Asana/Jira; owner and due date; proposed-vs-final diff.
3. Weeks 6–7: Evidence upload per obligation; exam-pack ZIP/PDF.
4. Weeks 8–9: Stripe; fintech-lending template.
5. Weeks 10–12: Pilot 5 CCOs via community-bank ops groups and fintech compliance Slack.

### Critic's Assessment
**Rating:** 7/10 | **Last critique:** 2026-12-25
**Strongest part:** Cardamon proved the job and hid the price. FRTracker is still research.
**Open question:** Will Cardamon publish a starter under ~$800/mo, or will FRTracker add "send to Jira"?

---

## #9 — CloseQueue  ·  69/100  ·  DECLINED
First added: 2026-11-14 | Last updated: 2026-12-25 | Score delta this week: −1

> When QuickBooks is already closed, hold the failed exports and replay them the morning the period opens — do not unlock the books.

### Score Breakdown
- Solo Buildability:   16/20  (failed-export inbox, QBO close date, replay queue, CSV fallback — no new accounting engine required)
- Value Clarity:       16/20  (the export died; the CPA will not reopen last month)
- Market Timing:       13/20  (down from 14 — ServiceTitan bug fix August 28, 2026 removed false-positive closed-period errors that fired even when the period was open. This reduces the visible complaint signal slightly. The true closed-period problem — exports failing because QBO IS closed — still sends the official "change the closing date" workaround.)
- B2B Monetisation:    13/20  ($149–$299 sits next to a bookkeeper's monthly close fee)
- Pull Factor:         11/20  (bookkeepers and office managers via accountant Slack, not a viral loop)

**Strengths:**
- ServiceTitan help for "The account period has closed" still tells the customer to edit QBO's closing date, then manually resync from the Journal Entry screen. That is the opposite of what a CPA wants.
- ServiceTitan's August 28, 2026 bug fix removed the false-positive error (batch exports failing even when the period was open). The remaining problem is exports that fail when the period IS actually closed — which still has no native queue solution.
- The October 2026 Gripe Report named ServiceTitan export death when the QBO month is closed as the largest single complaint cluster (8 of 34 seeded pains).

**Risks:**
- ServiceTitan or Intuit adding a hold-and-replay on the connector is the kill. No such feature has shipped as of December 2026.
- The August bug fix reduces the visible pain slightly — fewer complaints will now surface in community forums, making the market look smaller. But the structural problem (CPA closes the books, operator keeps billing) has not changed.
- A bookkeeper already parks failed batches in a folder. The subscription only works if replay is trusted enough to replace that folder.

**Verdict:** Worth pursuing. The bug fix is not the kill — it removes noise, not the structural problem. The kill is a hold-and-replay on the ServiceTitan connector itself.

### The Pitch
**Problem:** An HVAC or plumbing office runs jobs in ServiceTitan and books in QuickBooks Online. On the 3rd of the month the books are closed. A late invoice, a tip, or a change to an exported item hits the connector and dies with QBO error 6200. Vendor help says change the closing date. The CPA says do not. The office manager exports to Excel, waits until next month, and re-keys. ServiceTitan's October 15, 2026 updated help article still says the solution is to change the closing date.

**Solution:** CloseQueue watches the connector's failure list (CSV, email, or API where available). Anything that failed because the period is closed goes on a dated queue, not back into last month. When QBO's close date moves, the queue replays in order as a pack: original document, failure text, suggested posting date, and a one-click export the bookkeeper posts. It does not unlock last month.

**Target customer:** Office manager or outsourced bookkeeper at a 5–40 person US field-service company on ServiceTitan plus QBO, that closes the books monthly. Buyer: the bookkeeper or owner who already fights the 6200 error.

**Why now:** ServiceTitan's own article still tells you to reopen the period. The bug fix removed false-positive errors but did not add a queue. The structural conflict between field-service billing cycles and accounting close cycles has no native solution.

**Why they buy without being sold to:** After the third failed export of a closed month, the bookkeeper drops last month's error CSV on CloseQueue, sees twelve items waiting for the 1st, and stops asking the owner to unlock QBO.

**Revenue model:** $149/mo (1 QBO company, ServiceTitan CSV/email ingest, 200 queued rows). $249/mo (API where available, Slack when a replay pack is ready). $399/mo (3 entities, accountant seat). Annual −2 months. 14-day trial on one month of failed-export CSV.

**Unfair advantage:** The product refuses the vendor's published workaround. Incumbent connectors optimise for "sync now," which is what breaks the close.

### Solo Build Plan
1. Weeks 1–2: Parse ServiceTitan/QBO closed-period error text and a CSV of failed rows into a queue with original txn date vs close date.
2. Weeks 3–4: Replay pack PDF/CSV dated the first open day; do not write to QBO yet.
3. Weeks 5–6: QBO close-date read (accounting prefs) and a Slack ping when the period opens.
4. Weeks 7–8: Stripe; optional QBO bill/invoice create behind a confirm button.
5. Weeks 9–12: Pilot 6 bookkeepers who already keep a "failed export" folder.

### Critic's Assessment
**Rating:** 7/10 | **Last critique:** 2026-12-25
**Strongest part:** The demo is the customer's own 6200 errors, and the product's rule is the one their CPA already has.
**Open question:** Will ServiceTitan or Intuit queue closed-period updates natively instead of telling the customer to change the closing date?

---

## #10 — AdvisorAlert  ·  68/100  ·  UNCHANGED
First added: 2026-07-31 | Last updated: 2026-12-25 | Score delta this week: —

> Catch compliance gaps before the SEC exam does — continuous monitoring built for independent RIAs, not mega-firms.

### Score Breakdown
- Solo Buildability:   12/20  (email sampling in a regulated context; a 5-check MVP is still the scope; Gmail/Outlook OAuth is well-documented)
- Value Clarity:       17/20  (a deficiency letter is a 10-second pitch; the buyer's moment is unambiguous)
- Market Timing:       11/20  (Luna Compliance Firm plan at $699/mo includes email archiving and surveillance. Turret at $99/mo for outbound email surveillance covers 5 mailboxes. Luna Solo + Turret = $298/mo covers the jobs separately. The beachhead is narrower — inbox SAMPLING plus calendar in one product under $299/mo for 1–5 person shops.)
- B2B Monetisation:    17/20  ($299–$799/mo vs a $5K–$20K annual compliance consultant)
- Pull Factor:         11/20  (custodian referrals and study-group word-of-mouth, not public viral)

**Strengths:**
- Luna Compliance Firm plan ($699/mo) has email archiving and surveillance, but it starts at Firm — not Solo. The 1–5 person RIA that cannot afford the Firm plan or does not need 10 marketing reviews per month is still the gap buyer.
- Hadrius now covers 40+ messaging channels (Slack, Teams, WhatsApp, 40 platforms) — but no published starter price and explicitly enterprise-positioned based on help documentation.
- RIAs already pay consultants $5K–$20K per year. A monitoring subscription is an easy ROI comparison once a deficiency letter has arrived.

**Risks:**
- Luna can move email archiving/surveillance to the Solo plan. That is the kill condition. Watch Luna pricing updates monthly.
- Must be positioned as a monitoring tool, not compliance advice, or it creates adviser-registration issues.
- Hadrius could ship a micro-RIA starter from its existing funding.

**Verdict:** Hold the micro-RIA email-sampling beachhead. The gap between Luna Solo ($199/mo, no inbox sampling) and Luna Firm ($699/mo, full archiving) is the product.

### The Pitch
**Problem:** Independent registered investment advisors with $50M–$500M AUM typically have 1–5 employees, no dedicated CCO, and rely on an annual compliance consultant for $5,000–$20,000/year. The SEC expects continuous monitoring: reviewing client communications for solicitation violations, sampling marketing content, confirming trades match investment policy statements, maintaining a current compliance calendar. Luna Compliance Solo ($199/mo) covers the calendar and 10 marketing reviews per month. It does not sample client inbox. Hadrius covers 40+ messaging channels for larger firms at enterprise pricing. The 1–5 person shop wanting inbox sampling plus a compliance calendar under $300/mo has no product.

**Solution:** AdvisorAlert connects to Gmail or Outlook, samples 50 client communications per month, and flags language that could constitute testimonials, solicitations, or performance guarantees. It also maintains the compliance calendar (Form ADV due dates, custody rule filings, code of ethics deadlines) and lets the adviser submit marketing content for a plain-English compliance check. The weekly digest is the CCO's to-do list.

**Target customer:** Principal/de-facto CCO at a 1–5 person RIA, $50M–$500M AUM, on Schwab, Fidelity, or Pershing. Not a broker-dealer, not a family office. Buyer: the principal who is also the CCO.

**Why now:** Luna priced the micro-RIA seat and left the inbox alone. Hadrius proved the enterprise category. Turret ($99/mo) covers outbound-only surveillance. The 1–5 person shop wanting inbox sampling plus calendar plus marketing review in one product under $300/mo still has no self-serve option.

**Why they buy without being sold to:** An RIA principal who received an SEC deficiency letter for "inadequate email review" starts a free AdvisorAlert trial, connects the inbox, and sees the first flagged communication within 5 minutes.

**Revenue model:** $299/mo (email sampling for 1 inbox, compliance calendar, 12 framework checks). $499/mo (3 inboxes + marketing content review PDF upload). $799/mo (unlimited + trade surveillance from custodian data feeds). Annual −2 months. Free compliance calendar (no email connection required) as lead-generation entry point.

**Unfair advantage:** Inbox sampling built for the 1–5 person shop. Distribution through Schwab Advisor Services and Fidelity Institutional communities.

### Solo Build Plan
1. Weeks 1–2: Free compliance calendar (ADV, custody, code of ethics deadlines) — ship as a lead magnet with no email connection.
2. Weeks 3–4: Gmail/Outlook OAuth; email ingestion; AI flag for testimonials, performance guarantees, solicitation language with explainability.
3. Weeks 5–6: Compliance calendar integration; marketing content review (PDF/LinkedIn post upload).
4. Weeks 7–8: Stripe; free-calendar to paid-monitoring funnel; legal review of ToS.
5. Weeks 9–12: Pilot 5 micro-RIAs through Schwab advisor network referrals and IAA or NAPFA regional events.

### Critic's Assessment
**Rating:** 7/10 | **Last critique:** 2026-12-25
**Strongest part:** Luna priced the micro-RIA seat and still does not read the inbox on Solo. Hadrius still hides the price.
**Open question:** Does Luna put email archive or sampling on Solo, or does Hadrius ship a starter under $5K/year?

---
