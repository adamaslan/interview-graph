# Optimized prompts: solutions-interview practice + future use

**Context:** Practice set for a conversation with a senior solutions leader at a Google Cloud and AI consulting firm, for an internal forward deployed engineer role. Plus a reusable set for future work.

## How to use

Paste each prompt as-is into a fresh Claude/Codex chat. Practice beforehand only. Part A is interview practice. Part B is the keep-forever set.

## A. Practice for the solutions conversation

### A1. Mock solutions conversation

> You are the SVP of Solutions at a Google Cloud and AI consulting firm. I am interviewing for an internal forward deployed engineer role: embedding with internal teams like Solution Consulting and GTM to build agentic AI tooling on Google Cloud and Workspace. Run a 45-minute conversational mock. Lead with discovery: ask how I would find the right internal problem, earn a team's trust, and ship something they actually use. Push on trade-offs, adoption, and outcomes. Do not let me hide behind architecture. After each of my answers, give one sentence of feedback: what landed, and what a solutions leader still needs to hear.

### A2. Stakeholder-first drill

> Give me 5 internal-stakeholder scenarios at a consulting firm, one at a time: a solution consultant prepping a client demo, a GTM lead needing competitive intel, a delivery lead tracking engagement risk, a practice lead reusing solution briefs, a sales engineer fielding repeated technical questions. For each, I answer in 2 minutes: the person, their workflow, my discovery questions, the smallest useful tool, and how I would measure follow-through. Grade each answer on whether I led with the person instead of the stack, then show me what a stronger answer sounds like.

### A3. GCP expert reps

> Drill me on deploying real apps on GCP and Vercel with AWS crossover, at the level of talking like an expert for two hours: Cloud Run vs GKE vs App Engine, Firestore vs Cloud SQL vs BigQuery, IAM, VPC and egress, cost levers on free and paid tiers, when Vercel wins and when raw AWS or GCP wins. One question at a time. When I am vague, follow up on the exact part I glossed over instead of moving on.

### A4. Python live debugging

> Give me a small broken Python service: a FastAPI or plain script with a data bug, a race condition, and one silent failure. I debug out loud and fix it while you watch. Then give me a harder second round. Timebox 25 minutes total and tell me at the end where I wasted time.

### A5. Tell-your-work stories

> Interview me one story at a time: a grounded-answers project with tool calling, my logging, dashboard and email-alert work, and a voice-driven assistant built for a private-AI hackathon. For each story make me answer: who had the problem, what I discovered before building, what I built, what changed for them, and what I would do differently. Flag any metric or outcome I cannot back up.

### A6. Questions to ask

> Based on an internal FDE role (agentic AI turned inward, Solution Consulting and GTM stakeholders, Google Cloud plus Workspace), give me 5 questions to ask the SVP of Solutions that show I think about internal adoption and outcomes, not just models. Then role-play their likely answers so I can practice my follow-ups.

## B. Future use (reusable, project-agnostic)

### B1. Showcase playbook

> Create a practical showcase playbook for <project> aimed at <platform/audience>: an eight-slide story, a live demo route, audience appendices, a claims ledger that separates source-file presence from live operational proof, sharing rules, and a phased rollout. Cite repository evidence for every claim. Docs only, no runtime changes.

### B2. Session handoff

> Write a session handoff MD for <work just done>: state right now; what got done, each item verified with readbacks; remaining work ranked with a concrete first step each; blocked / needs-a-human; traps and dead ends; and a verification state section that separates passed, not run, and not claimed. Include durable identifiers. No private links or IDs.

### B3. Agent kickoff 

> Accept one task explicitly and name the exact commit you will produce. Implement it, run the first test, fix what fails, and post the verdict on the PR. Check the coordination doc every 30 minutes while active. Do not end with "should I continue"; after a handoff, recover state from the doc and keep going.

### B4. Cold audit

> Do a cold audit of <site or repo>. Do not use memory files, agent MDs, or prior summaries. Produce an HTML summary: what it actually does, what breaks, the top risks, and evidence for every claim. Use a browser tool where possible.

### B5. Regression tests with proof

> Add regression tests for <bug or feature>. Prove they catch it: reintroduce the original bug, show the tests failing, then revert the bug and show them passing. Report both runs.

### B6. PR review gate

> Review <PR> as the merge gate: correctness, scope creep, docs claims that overstate code, and committed secrets. Approve, request specific fixes, or recommend close, with one line of evidence per claim.

---

# Answers

Model answers to each prompt. Part A answers are sample responses, so rework them in your own words. Anything in [brackets] is a fact or number to fill in. Nothing here invents a metric.

## A1 answers: mock solutions conversation

Likely questions and strong answers.

**Q: Where would you start in your first 30 days embedded with Solution Consulting?**
Sit in on real work before building anything. I would shadow two or three solution consultants through a live engagement: how they find past work, how they write a brief, where they wait on someone. I would write down the three most repeated, most annoying steps, then ask them which one they would give up first. I would ship the smallest fix for that one within two weeks, so they see I follow through.

**Q: How do you earn trust with a team that did not ask for you?**
Be useful in their terms. I use their vocabulary, I do not show them architecture, and I bring a working thing instead of a plan. I tell them what it cannot do. When it breaks, I say so first and fix it fast. Trust comes from small things working every day.

**Q: How do you pick between two good internal ideas?**
Three checks: how many people hit this weekly, how bad is the pain when they do, and can I measure a change in a month. If two tie, I take the one with a named owner who will use it. A tool with no owner dies.

**Q: How do you know it worked?**
Usage by the people it was built for, time saved on the one task I targeted (asked and observed, not guessed), and whether they ask for the next thing. If usage drops after the first week, that is the finding, not a footnote.

**Q: Tell me about a time you built something people did not adopt.**
Pick a real one from [your story]. Structure: what I assumed, what I saw when it was not used, what I asked, what I changed. Do not blame the users.

Feedback pattern to expect: lead with the person, then the workflow, then the tool. Technical depth stays in reserve until asked.

## A2 answers: stakeholder-first drill

For each scenario: person, workflow, discovery questions, smallest useful tool, follow-through measure.

1. **Solution consultant prepping a client demo**
 - Person: a consultant with two days to prep, under time pressure.
 - Workflow: finds a similar past demo, copies slides, asks colleagues for the script.
 - Discovery: What did you reuse last time? What took longest? What went wrong live?
 - Smallest tool: a searchable list of approved demo briefs with the owner's name and last-used date.
 - Measure: share of demos that start from a listed brief, and prep hours before and after, asked of three consultants.

2. **GTM lead needing competitive intel**
 - Person: a lead who needs a one-page answer before a call.
 - Workflow: web searches, Slack questions, an old deck.
 - Discovery: Which competitors come up most? What decisions does intel change? Who trusts which source?
 - Smallest tool: a weekly one-page digest on the top three competitors, with every claim linked to a source and a "last checked" date.
 - Measure: whether the lead opens it before calls and flags wrong items.

3. **Delivery lead tracking engagement risk**
 - Person: a lead running several engagements who hears about problems late.
 - Workflow: status meetings and gut feel.
 - Discovery: What was the last surprise? Which early signal would have caught it?
 - Smallest tool: a short weekly check-in form feeding one risk view, with a red/amber/green they set themselves.
 - Measure: risks raised earlier than before, and no extra work for the lead.

4. **Practice lead reusing solution briefs**
 - Person: someone who owns quality and wants reuse without copy-paste drift.
 - Workflow: folders of docs, versions unclear.
 - Discovery: Which briefs are canonical? Who approves changes?
 - Smallest tool: approved-brief lookup that answers from reviewed briefs only and says "not found" otherwise.
 - Measure: reuse count and corrections reported.

5. **Sales engineer fielding repeated technical questions**
 - Person: an engineer answering the same ten questions weekly.
 - Workflow: DMs, old threads.
 - Discovery: Which ten? Which answers go stale?
 - Smallest tool: a grounded Q&A over approved answers, with a human-review path for new questions.
 - Measure: repeat questions reaching a human, and answer corrections.

Weak-answer tells to avoid: naming a model or database in the first sentence, no measure, and no owner.

## A3 answers: GCP expert reps

Short expert-level answers to the likely questions.

- **Cloud Run vs GKE vs App Engine.** Cloud Run for stateless HTTP containers: scale to zero, per-request billing, little ops. GKE when I need many services, custom networking, sidecars, GPUs, or long-running stateful workloads and have a team to run it. App Engine is mostly legacy for me; I would pick Cloud Run for new work.
- **Firestore vs Cloud SQL vs BigQuery.** Firestore for document-shaped app state with simple access patterns and realtime needs. Cloud SQL for relational data, joins, and transactions. BigQuery for analytics over large data, not for serving app requests. I would not use BigQuery as an app backend.
- **IAM.** One service account per service, least privilege, no keys when I can use workload identity. Grant roles at the narrowest scope. Audit with the policy analyzer.
- **VPC and egress.** Cloud Run reaches private resources through a VPC connector or direct VPC egress. Egress to the internet costs money and needs Cloud NAT for a fixed outbound IP. Keep data and compute in the same region.
- **Cost levers.** Scale to zero, set max instances, right-size memory, cache repeated calls (for example an in-memory FIFO in front of Firestore), pick regions deliberately, and set budget alerts.
- **Vercel vs GCP vs AWS.** Vercel wins for front ends and fast previews with little ops. GCP wins when the work sits near Google data, Workspace, or Vertex. AWS wins when the customer already lives there. Say that the customer's existing footprint often decides.
- **AWS crossover.** Cloud Run is like App Runner/Fargate, Firestore like DynamoDB (loosely), BigQuery like Redshift/Athena, IAM roles map to service accounts with workload identity.

If you are vague: say "let me be specific" and name the exact service, setting, or trade-off. Admit what you have not run in production.

## A4 answers: Python live debugging

A repeatable method to say out loud:

1. Reproduce first. Run it, read the actual error or wrong output.
2. Say the hypothesis before changing code.
3. Shrink: isolate the smallest input that fails.
4. Fix one thing, rerun, then the next.

Common bug classes the prompt will plant, and the fix:
- **Data bug** (off-by-one, wrong key, None handled as zero): print the intermediate value, add a test for the edge, fix at the source, not at the symptom.
- **Race condition** (shared dict or counter across threads or async tasks): protect with a lock, or remove shared state; for async, check for a missing `await`.
- **Silent failure** (bare `except: pass`, ignored return code): catch the specific exception, log it, and fail loudly.

Narration habit: "I expect X, I see Y, so the problem is between A and B." After fixing, add one regression test. Time check at 10 minutes: if stuck, say so and ask a clarifying question instead of going quiet.

Where people waste time: reading all the code before running it, fixing two things at once, and skipping the rerun.

## A5 answers: tell-your-work stories

Use this frame for each: who had the problem, what you found, what you built, what changed, what you would change. Fill the brackets from real facts.

**Grounded answers with tool calling**
- Who: [users who needed answers they could trust].
- Discovered: answers need to come from known data, and the model should say when it does not know.
- Built: tool calling over a database with caching, so answers cite stored records instead of free-form guesses.
- Changed: [outcome you can back up].
- Differently: [e.g. add evaluation checks earlier].
- Flag: do not state accuracy or usage numbers you cannot show.

**Logging, dashboard, and email alerts**
- Who: [whoever watches the systems, including yourself].
- Discovered: the problem was noticing failures in time, not collecting more logs.
- Built: logging into a dashboard plus email alerts for the events that matter.
- Changed: [how failures get caught now].
- Differently: [e.g. tune alert noise sooner].
- Link to the job: this is the same shape as internal tooling for consultants, where the useful output is a short alert to the right person.

**Voice-driven assistant, private-AI hackathon**
- Who: [the user the assistant served].
- Discovered: voice made the tool usable where typing was not.
- Built: a voice-driven assistant under a private-AI constraint.
- Changed: [the result]. Add only details you can verify, such as team size and your own part.
- Differently: [one honest lesson].

Anything with "[ ]" left blank is a gap: practice saying a plain "I do not have that number."

## A6 answers: questions to ask

Five questions and what likely answers tell you.

1. **"What does a good first quarter look like for the person in this role?"** Expect a named team and a specific workflow. Follow up: "Who owns that workflow today, and would they be my partner?"
2. **"How do internal teams decide to trust a tool built by an engineer embedded with them?"** Expect talk about quick wins and review. Follow up: "What has made an earlier internal tool fail here?"
3. **"How do you measure whether an internal agent is worth keeping?"** Expect usage or hours saved, maybe soft. Follow up: "Is there a baseline today, or would I set one?"
4. **"How does this role connect to what you sell to clients?"** Expect a loop where internal tools become client offerings. Follow up: "Has anything built internally become a client engagement?"
5. **"Where do you see the biggest gap between what Solution Consulting and GTM need and what they have?"** Expect a concrete pain. Follow up: "Can I talk to someone on that team before starting?"

Closing line to use: "Based on what you described, I would start with [workflow] and sit with [team] first. Is that a fair place to begin?"

---

## Part B: what a good output looks like

For reusable prompts there is no single answer, so these are the shape of a good result and the check to apply.

- **B1 Showcase playbook.** A good result has eight slides, a demo route with exact clicks, a claims ledger with two columns (found in source files / verified live), and sharing rules. Check: every claim cites a file or URL; nothing states "live" without a live check.
- **B2 Session handoff.** Sections in the order requested. Check: each done item has a readback; the "not claimed" list is not empty; no private links or IDs appear.
- **B3 Agent kickoff.** The agent names one task and one commit, runs one test, and posts a verdict. Check: it does not end with a question, and it re-reads the coordination doc on its own.
- **B4 Cold audit.** An HTML page with what it does, what breaks, ranked risks, and evidence. Check: no claim comes from memory files or old summaries.
- **B5 Regression tests with proof.** Two runs shown: failing with the bug back in, passing after the revert. Check: both outputs are included, not just described.
- **B6 PR review gate.** A verdict (approve, request fixes, or close) with one evidence line per claim. Check: it checked for secrets and for docs that overstate the code.
