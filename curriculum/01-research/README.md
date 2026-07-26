# Module 01 — User research & synthesis

**Goal:** Generate evidence about people and context before locking a solution. Your psychology edge lives here.

## Learning outcomes

- Write a focused research plan with questions tied to decisions  
- Run lightweight interviews and/or observational studies ethically  
- Synthesize raw notes into **insights** (not quotes alone)  
- Separate observation, interpretation, and recommendation  

## Why this module exists

Most failed products skip research or do “validation theater.” Product design starts by reducing uncertainty about:

- Who struggles  
- What they are trying to do  
- Context, constraints, workarounds  
- What “success” means to them  

## Core skills

### 1. Research questions vs. interview questions

| Research question (decision-oriented) | Interview question (askable) |
|--------------------------------------|------------------------------|
| How do engineers triage production incidents today? | Walk me through the last incident you handled. |
| What causes people to abandon onboarding? | Show me how you signed up; where did you hesitate? |

### 2. Methods ladder (start left)

1. **Secondary** — docs, support tickets, analytics, app reviews  
2. **Observation** — watch real use (with permission)  
3. **Interviews** — 30–45 min, task-focused  
4. **Surveys** — only after you know what to measure  
5. **Diary / longitudinal** — later, when needed  

For this curriculum: **3–5 interviews or solid observations** beat a 200-person unfocused survey.

### 3. Synthesis

- Affinity map notes into clusters  
- Write insights as: **Observation + meaning + design implication**  
- Capture surprises and contradictions  

Example insight:

> *Observation:* On-call engineers keep a personal Notion doc of “real runbooks” because the official wiki is outdated.  
> *Meaning:* Trust in official docs is low; speed depends on tribal knowledge.  
> *Implication:* Any incident tool must surface verified steps and make updating cheaper than side docs.

## Exercises

### A — Research plan

Fill [`templates/research-plan.md`](../../templates/research-plan.md) for your active project.

### B — Five interviews (or equivalent)

- Recruit from real users of the product/problem (friends-of-friends OK if they match the profile)  
- Record only with consent; anonymize notes  
- Use open prompts: “Tell me about the last time…”, “Show me how…”  

### C — Insights memo

1–2 pages:

- Context and method  
- 5–8 insights  
- Open questions still remaining  
- What you will **not** design yet (unknowns)

## Ethics baseline

- Informed consent; easy opt-out  
- No deceptive research without clear justification and debrief  
- Do not publish raw identifiable data in this public repo  
- Respect NDAs and workplace confidentiality (sanitize Project 3)

## Ship criteria

- [ ] Research plan completed before major UI work  
- [ ] Evidence from ≥3 people or rich observational sessions  
- [ ] Insights memo with design implications  
- [ ] Assumptions list updated (what is validated vs. still guessed)

## Common pitfalls

- Interviewing only stakeholders, not users  
- Asking “Would you use this?” about a vague idea  
- Treating quotes as insights  
- Skipping synthesis and jumping to solution  

## Next

→ [Module 02 — Problem framing](../02-problem-framing/)
