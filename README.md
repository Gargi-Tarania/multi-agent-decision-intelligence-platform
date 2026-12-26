Ahead AI | Proactive customer support with two AI agents
Help support teams spot what a customer may need next, check what could get in the way, and decide where to intervene.

I built Ahead AI to explore a product question. Can a support team act on early signs of a problem without overwhelming staff with false alarms or contacting customers too soon?

The working prototype, Humana Ahead, gives a Member Advocate two decisions to make. First, does the evidence suggest an upcoming procedure? Second, is there an administrative issue worth acting on before that procedure?

Built by Gargi Tarania · Independent product prototype · 250 synthetic members · Simulated outreach

Walkthrough · Product decisions · Measuring impact · Run locally · Technical reference
Walkthrough
Imagine a member mentions a possible knee replacement during a benefits call. The call summary gives the advocate a reason to look closer. It leaves two questions open. Is the surgery likely to happen soon? If it is, does the member have everything in place?
Step	What the advocate sees and does
1. Select members	Open Start my assessment and review recent claims, calls, authorizations and activity. Select the members to investigate.
2. Check the evidence	Click Scan for upcoming procedures. Expand the evidence behind the predicted event, estimated timing, confidence and likelihood of contacting support.
3. Choose who needs a closer look	Review eligibility and select a subset of the scan results. Click Run readiness assessment.
4. Review the next action	Inspect the checklist, score deductions and highest-priority issue. If a facility is outside the member’s network, review alternatives drawn from the provider directory and network records.
5. Decide whether to reach out	Review the proposed action before approving any simulated outreach. The prototype sends no messages to members.
In this example, the advocate might verify the planned facility before discussing alternatives. A passing mention of surgery alone is a weak reason to contact someone.
Product decisions
The most important design choice was separating a prediction from a verified fact. A model can interpret a conversation. The member’s plan and provider records determine which administrative requirements apply.
Component	Responsibility	Boundary
Care Intent Agent · Agent 1	Infers a likely care event, timing and contact risk from member and plan context, historical claims and recent Agent Assist summaries.	Cannot see provider-network or prior-authorization tables. It can request one recent transcript if a summary is materially ambiguous.
Readiness rules	Check coverage, network status, prior authorization, referrals, benefits and costs. Calculate the readiness score and show deductions.	The backend owns the facts and scoring logic. Provider alternatives must come from the underlying records.
Administrative Readiness Agent · Agent 2	Prioritizes the next administrative action based on unresolved checks.	Cannot change the checks or the score. Running this stage reuses the existing intent assessment.
Member Advocate	Selects the cases for each stage, reviews evidence and approves simulated outreach.	Each assessment requires an explicit action.
Why keep two review steps?
A second selection adds work for the advocate. It also lets them stop when the evidence is weak, avoid unnecessary model calls and focus on cases where a readiness check could change their next decision. A pilot should test whether that benefit justifies the extra review time.

Browsing, searching and selecting members make zero OpenAI calls. Each assessment batch is capped at 25 members. Results are scoped to the selection for that stage.
Care Intent Confidence is an estimate for review, not a calibrated clinical probability. The prototype provides administrative support only. It cannot diagnose conditions or recommend treatment.

Measuring impact
Product hypothesis — Earlier review will help advocates resolve more administrative issues before a scheduled event, while keeping unnecessary outreach and review time low.

The Impact & Cost page reports model calls by agent, input and output tokens, transcript fallbacks, estimated inference spend and latency. These describe the cost and performance of running the prototype. Business outcomes remain unvalidated.
Proposed pilot
Start in shadow mode. Have reviewers independently label upcoming events and actionable issues, then compare their judgments with the system’s predictions. Once quality is sufficient for advocate review, compare assisted and standard workflows on similar cases.
Question	Measure
Did the team resolve issues in time?	Share of confirmed administrative issues resolved before the scheduled event, including issues the system missed.
Did the scan surface the right cases?	Precision and recall against independently reviewed cases, broken down by confidence threshold.
Were recommendations useful?	Share of proposed actions advocates accepted, edited or dismissed, with reasons.
What did the workflow cost?	Advocate review minutes and inference spend per confirmed actionable issue.
Did interventions create extra work for customers?	Unnecessary outreach rate and repeat contacts about the same issue.
Beyond healthcare
The same product question applies whenever a team can spot an upcoming event and verify its prerequisites. These are potential extensions. The current implementation covers healthcare administration.
Workflow	Early signal	Record to check	Decision for a human
Enterprise onboarding	A customer mentions a launch date	Access permissions and integration status	Escalate a missing permission before launch
E-commerce	A shopper mentions a delivery deadline	Inventory and shipment milestones	Offer a feasible fulfillment alternative
Travel	A traveler asks about a tight connection	Itinerary and current flight status	Review rebooking options with the traveler
Run locally
Windows quick start
Double-click start.bat in the project root. The launcher checks for Python and Node.js and may install Python 3.12 and Node.js LTS through winget if missing. If Windows needs a fresh terminal or winget is unavailable, follow the launcher's instructions.

The launcher creates backend/venv, installs Python and npm dependencies, prompts for an OpenAI API key with hidden input and validates the application. It starts FastAPI on port 8000 and Vite on port 5173, then opens the landing page when both services are ready.

For a first run, select one member and check Impact & Cost after each assessment. Live API requests may incur charges.