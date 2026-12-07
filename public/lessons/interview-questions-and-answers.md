# Interview practice: questions and answers

Sample answers for an internal tooling and solutions conversation. Rework them in your own words. Anything in [brackets] is a fact or number to fill in. Nothing here invents a metric.

## Working with internal teams

**Where would you start in your first 30 days embedded with a team?**
Sit in on real work before building anything. Shadow two or three people through live work: how they find past material, how they write a brief, where they wait on someone. Write down the three most repeated, most annoying steps, then ask which one they would give up first. Ship the smallest fix for that one within two weeks, so they see follow-through.

**How do you earn trust with a team that did not ask for you?**
Be useful in their terms. Use their vocabulary, skip the architecture, and bring a working thing instead of a plan. Say what it cannot do. When it breaks, say so first and fix it fast. Trust comes from small things working every day.

**How do you pick between two good ideas?**
Three checks: how many people hit this weekly, how bad is the pain when they do, and can I measure a change in a month. If two tie, take the one with a named owner who will use it. A tool with no owner dies.

**How do you know it worked?**
Usage by the people it was built for, time saved on the one task I targeted (asked and observed, not guessed), and whether they ask for the next thing. If usage drops after the first week, that is the finding, not a footnote.

**Tell me about a time you built something people did not adopt.**
Pick a real one from [your story]. What I assumed, what I saw when it was not used, what I asked, what I changed. Do not blame the users.

## Stakeholder scenarios

For each: the person, their workflow, discovery questions, the smallest useful tool, and how to measure follow-through.

**A consultant prepping a client demo.**
They have two days, find a similar past demo, copy slides, and ask colleagues for the script. Ask: What did you reuse last time? What took longest? What went wrong live? Smallest tool: a searchable list of approved demo briefs with the owner's name and last-used date. Measure: share of demos that start from a listed brief, and prep hours before and after.

**A sales lead needing competitive intel.**
They need a one-page answer before a call and rely on web searches, chat questions and an old deck. Ask: Which competitors come up most? What decisions does intel change? Which sources do you trust? Smallest tool: a weekly one-page digest on the top three competitors, every claim linked to a source with a "last checked" date. Measure: whether they open it before calls and flag wrong items.

**A delivery lead tracking engagement risk.**
They hear about problems late and run on status meetings and gut feel. Ask: What was the last surprise? Which early signal would have caught it? Smallest tool: a short weekly check-in form feeding one risk view, with a red/amber/green they set themselves. Measure: risks raised earlier, and no extra work for the lead.

**Someone reusing solution briefs.**
They want reuse without copy-paste drift, and the versions are unclear. Ask: Which briefs are canonical? Who approves changes? Smallest tool: a lookup that answers from reviewed briefs only and says "not found" otherwise. Measure: reuse count and corrections reported.

**An engineer fielding repeated technical questions.**
They answer the same ten questions weekly in DMs and old threads. Ask: Which ten? Which answers go stale? Smallest tool: grounded Q&A over approved answers, with a human-review path for new questions. Measure: repeat questions reaching a human, and answer corrections.

Weak answers name a model or database in the first sentence, give no measure, and have no owner.

## Cloud and deployment

**Cloud Run vs GKE vs App Engine?**
Cloud Run for stateless HTTP containers: scale to zero, per-request billing, little ops. GKE for many services, custom networking, sidecars, GPUs, or long-running stateful work, when a team can run it. App Engine is mostly legacy; pick Cloud Run for new work.

**Firestore vs Cloud SQL vs BigQuery?**
Firestore for document-shaped app state with simple access patterns and realtime needs. Cloud SQL for relational data, joins and transactions. BigQuery for analytics over large data, not for serving app requests.

**How do you handle IAM?**
One service account per service, least privilege, no keys when workload identity works. Grant roles at the narrowest scope. Audit with the policy analyzer.

**VPC and egress?**
Cloud Run reaches private resources through a VPC connector or direct VPC egress. Internet egress costs money and needs Cloud NAT for a fixed outbound IP. Keep data and compute in the same region.

**What are your cost levers?**
Scale to zero, set max instances, right-size memory, cache repeated calls (for example an in-memory FIFO in front of Firestore), pick regions deliberately, set budget alerts.

**Vercel vs GCP vs AWS?**
Vercel wins for front ends and fast previews with little ops. GCP wins near Google data, Workspace or Vertex. AWS wins when the customer already lives there. The customer's existing footprint often decides.

**How does it map to AWS?**
Cloud Run is like App Runner or Fargate, Firestore like DynamoDB (loosely), BigQuery like Redshift or Athena, and IAM roles map to service accounts with workload identity.

If you are vague, say "let me be specific" and name the exact service, setting or trade-off. Admit what you have not run in production.

## Python debugging

**How do you debug live?**
1. Reproduce first. Run it, read the actual error or wrong output.
2. Say the hypothesis before changing code.
3. Shrink to the smallest input that fails.
4. Fix one thing, rerun, then the next.

**What bugs should you expect, and what is the fix?**
- Data bug (off-by-one, wrong key, None handled as zero): print the intermediate value, add a test for the edge, fix at the source, not the symptom.
- Race condition (shared dict or counter across threads or tasks): use a lock or remove shared state. For async, check for a missing `await`.
- Silent failure (bare `except: pass`, ignored return code): catch the specific exception, log it, fail loudly.

**What should you say out loud?**
"I expect X, I see Y, so the problem is between A and B." After fixing, add one regression test. At the 10 minute mark, if stuck, say so and ask a clarifying question instead of going quiet.

Where people waste time: reading all the code before running it, fixing two things at once, skipping the rerun.

## Telling your work

Frame each story the same way: who had the problem, what you found, what you built, what changed, what you would change.

**A grounded-answers project with tool calling.**
Who: [users who needed answers they could trust]. Found: answers must come from known data, and the model should say when it does not know. Built: tool calling over a database with caching, so answers cite stored records. Changed: [outcome you can back up]. Differently: [for example, add evaluation checks earlier]. Do not state accuracy or usage numbers you cannot show.

**Logging, a dashboard and email alerts.**
Who: [whoever watches the systems]. Found: the problem was noticing failures in time, not collecting more logs. Built: logging into a dashboard plus email alerts for the events that matter. Changed: [how failures get caught now]. Differently: [for example, tune alert noise sooner]. This is the shape of good internal tooling: a short alert to the right person.

**A voice-driven assistant for a private-AI hackathon.**
Who: [the user it served]. Found: voice made it usable where typing was not. Built: a voice assistant under a private-AI constraint. Changed: [the result]. Differently: [one honest lesson]. Add only details you can verify.

If a bracket is blank, practice saying a plain "I do not have that number."

## Questions to ask them

1. **What does a good first quarter look like for the person in this role?** Expect a named team and a specific workflow. Follow up: Who owns that workflow today, and would they be my partner?
2. **How do internal teams decide to trust a tool built by an embedded engineer?** Expect quick wins and review. Follow up: What made an earlier internal tool fail here?
3. **How do you measure whether an internal tool is worth keeping?** Expect usage or hours saved. Follow up: Is there a baseline today, or would I set one?
4. **How does this role connect to what you sell to clients?** Expect internal tools becoming client offerings. Follow up: Has anything built internally become a client engagement?
5. **Where is the biggest gap between what teams need and what they have?** Expect a concrete pain. Follow up: Can I talk to someone on that team before starting?

Closing line: "Based on what you described, I would start with [workflow] and sit with [team] first. Is that a fair place to begin?"
