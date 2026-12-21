# Academy Follow — Program

**Status:** 🟡 DRAFT  
**Last updated:** 2026-12-21  
**Canonical location:** `docs/academy/PROGRAM.md`  
**Endgame:** pick **Topic × Technology × Pain × Need** and build a startup around that intersection.

Philosophy lives in [WHY.md](./WHY.md). This file is the **executable curriculum**: assignments, weekly to-dos, research, exploration (Pursuits), the pick, and the company.

No traditional grades, tests, or homework. Assessment is **ships** (things in the world) plus **letters** (what users, teammates, and you can honestly say).

---

## Map (three Academy layers → our loop)

The Academy overlays its network on three layers. We keep the names and make the endgame explicit.

```mermaid
flowchart TD
  subgraph layers [Academy layers we follow]
    C[Courses: short high-impact briefs]
    P[Pursuits: student-chosen quests]
    O[Co-ops: real companies, learn by doing]
  end
  subgraph loop [Follow loop]
    A[Assignments]
    T[Weekly to-dos]
    R[Research]
    E[Exploration]
    K["Pick: Topic x Technology x Pain x Need"]
    S[Startup: ship, users, revenue or a real role]
  end
  C --> A
  P --> E
  O --> S
  A --> T
  T --> R
  R --> E
  E --> K
  K --> S
```

| Academy layer | In this Follow | Success looks like |
|---------------|----------------|--------------------|
| **Courses** | Time-boxed **assignments** (2 days–4 weeks) | You can teach the brief back with a thing you made |
| **Pursuits** | **Exploration** you chose; staff does not pick the object | Extreme ownership; audacious goal; weekly proof of life |
| **Co-ops** | Real operator time *or* your own company as the job | A named supervisor / customer, not a simulated classroom |

Graduation from *this* Follow is not a certificate. It is either **a venture that has users (or revenue)** or **a hard-to-replace seat** at a fast-growing company. Both are wins. Drifting is not.

---

## TTPN — the pick (endgame canvas)

You may explore many Pursuits. You may only **commit** to one TTPN at a time.

```text
TOPIC        where you will stay when it is boring
TECHNOLOGY   the capability that makes a new solution possible now
PAIN         a named person + job-to-be-done + current hack
NEED         what they will pay for or change behavior for
```

**Pass tests (all required before Sprint 5):**

1. **Named human:** you can point to a real person (not “enterprises”) who felt the pain last month.
2. **Need test:** they attempted a workaround or asked “when can I use this?”
3. **Tech leverage:** without the technology, the solution is a consultancy, not a company.
4. **You:** you will still care about the topic after the dopamine of the idea is gone.
5. **Kill file:** two rival ideas are written down as *not this*, with dates.

**Fail looks like:** a pitch deck, a domain name, and zero conversations.

Copy this block into `pursuits/<your-name>/TTPN.md` when you pick:

```markdown
# TTPN — <working title>

- Topic:
- Technology:
- Pain (person, job, current hack):
- Need (pay / switch / waitlist behavior):
- Why me, why now:
- Killed ideas (2+):
- First ship this week:
- User conversations so far (link notes):
```

---

## Weekly to-dos (every builder, every week)

These are not homework. They are **how you prove you are still in the program**.

- [ ] **Ship** one visible artifact (demo, PR, letter, prototype, waitlist, invoice).
- [ ] **Talk** to at least one user, teammate, or operator. Log it (who, what you heard, what you will change).
- [ ] **Write** half a page: what you believed Monday that is false now.
- [ ] **Help** one peer’s Pursuit for 30 minutes (review, intro, pair).
- [ ] **Ask** for one audacious thing (an intro, a dataset, a desk, compute, a no).
- [ ] **TTPN hygiene:** if you have picked, update the canvas; if not, update the exploration log.

Miss two weeks in a row without a written pause → you paused yourself. Re-enter with a ship, not an apology.

---

## Sprints

Timeboxes assume a **Founding Follow** of ~12 weeks (a compressed echo of a one-year fellowship). Stretch any sprint; do not skip the pick.

### Sprint 0 — Orientation (1 week)

**Goal:** you can say why *you* build, in writing, without quoting anyone.

| ID | Assignment | Output | Verify |
|----|------------|--------|--------|
| A0.1 | Read [WHY.md](./WHY.md) end to end | 5 margin notes, one per pillar | File exists; each pillar has a sentence *you* disagree with or double down on |
| A0.2 | Builder letter | 500–800 words: what you have already made, what room you outgrew | Another builder can repeat your story |
| A0.3 | Agency audit | List of last 90 days: self-started vs assigned work | Ratio visible; no padding |

**Don’t:** design a logo. **Do:** tell the truth about your last unfinished project.

### Sprint 1 — Assignments / Courses (2 weeks)

**Goal:** short, high-impact reps. Learn from primary sources, then make.

| ID | Assignment | Output | Verify |
|----|------------|--------|--------|
| A1.1 | **48-hour ship** | A URL or binary someone else can use without you in the room | Peer completes the happy path in 10 minutes |
| A1.2 | **Founder brief** | One essay or talk from an operator *about a ship*, not a motivational clip; 1-page teardown | You name one decision you would have made differently |
| A1.3 | **Frontier lab** | Thin rebuild of one AI-era capability (agent, model, payment, robot data, infra) | README: what the machine did vs what you judged |
| A1.4 | **Indispensable note** | One-page: how a junior becomes hard to replace at a fast-growing company | A working operator marks “true” or “naive” on three lines |

### Sprint 2 — Research (2 weeks)

**Goal:** know a domain well enough to be embarrassed by your first idea.

| ID | Assignment | Output | Verify |
|----|------------|--------|--------|
| A2.1 | **Domain map** | Actors, money flows, regulation, incumbents, weird edge players | Diagram + 10 sources |
| A2.2 | **Pain interviews** | 10 conversations with people who have the job | Notes with quotes; no “I talked to a friend who might know someone” |
| A2.3 | **Technology landscape** | What became possible in the last 24 months that was fantasy before | One “why now” paragraph that would survive a skeptic |
| A2.4 | **Counter-research** | Best argument your idea is a feature, a hobby, or illegal | You do not rebut it in the same paragraph |

Research is for **choosing**, not for looking busy. If an interview kills the idea, that is a successful assignment.

### Sprint 3 — Exploration / Pursuits (3–4 weeks)

**Goal:** run one or more Pursuits you chose. Staff (or the harness) may connect people and remove blockers. Staff may **not** assign the object.

Rules (Academy-shaped):

- You pick the quest. Extreme ownership of the outcome.
- Multiple Pursuits are allowed; one must be primary.
- A Pursuit may include travel, a deep rabbit hole, a weekend company, or a piece of hardware. If it needs money or intros, write the ask; this Follow does not promise to pay for Japan — it promises to take the ask seriously.
- Log weekly: hours, ships, what got weirder.

| ID | Assignment | Output | Verify |
|----|------------|--------|--------|
| A3.1 | **Primary Pursuit charter** | Goal, constraint, 3-week milestone, kill criterion | Another builder can explain it |
| A3.2 | **Public build log** | Weekly, short, dated | Three entries minimum |
| A3.3 | **Secondary rabbit hole** | A documented dead end *or* a surprising keep | Dead ends count |
| A3.4 | **Density** | One in-person table or equivalent (see Culture in WHY) | Photo or guest list; no pitch decks at dinner |

### Sprint 4 — Pick (1 week)

**Goal:** TTPN committed. Two ideas killed.

| ID | Assignment | Output | Verify |
|----|------------|--------|--------|
| A4.1 | **TTPN canvas** | `pursuits/<name>/TTPN.md` | All five pass tests above |
| A4.2 | **Kill memo** | Two ideas, why not, what you reused | Dated; not sarcastic one-liners |
| A4.3 | **First ten** | List of the next 10 users you will actually contact | Names or roles + channel, not “growth” |
| A4.4 | **Path split** | One page: *company* vs *co-op / join* as the 90-day plan | You pick a primary; the other is backup, not fog |

Some of the world’s most useful builders work *inside* great companies. Picking a co-op or a full-time seat after a real Pursuit is a graduation, not a consolation.

### Sprint 5 — Build (ongoing; first 4 weeks gated)

**Goal:** the TTPN is a startup in the world, or you are in the arena at a company.

| ID | Assignment | Output | Verify |
|----|------------|--------|--------|
| A5.1 | **Weekly ship cadence** | Something users can touch every week | Changelog dates |
| A5.2 | **Need evidence** | Waitlist with behavior, paid pilot, LOI, or retained usage | One of those four; screenshots of vanity metrics do not count |
| A5.3 | **Operator hours** | Co-op, contract, or founder-mode hours with a named counterpart | Counterpart can be emailed |
| A5.4 | **Team of two** | A co-founder, first hire, or committed collaborator *or* a written reason you stay solo | No “open to co-founders” banner without a job spec |

---

## Co-ops (learn by doing)

Do not simulate Stripe. Go where the work is.

**Counts as a co-op:**

- Paid or unpaid work with a scope, a supervisor, and a calendar.
- A substantial open-source stint with maintainers who will say you were useful.
- Founder-mode at your own company after TTPN pick (the company *is* the co-op).

**Does not count:**

- Watching lectures.
- “Advisor” in name only.
- A pitch competition with no customer.

If you are not in San Francisco, density is on you: commute to the nearest cluster, or build a table that meets weekly. The Academy’s claim that SF is the highest-density tech talent on Earth is their geographic strategy. Ours is: **do not learn alone.**

---

## Roles in a Follow cohort

| Role | Job | Stop doing |
|------|-----|------------|
| **Builder** | Own a Pursuit; hit weekly to-dos | Waiting to be assigned passion |
| **Peer** | 30-minute helps; honest letters | Inflating each other’s metrics |
| **Operator / supervisor** | Co-op counterpart or weekly reviewer | Grading |
| **Harness / staff** | Remove blockers, intros, keep TTPN honest | Picking the startup idea |

Parents (Academy’s closing note, followed in spirit): you are not the customer of a ranking. You are a witness. Ask to see ships.

---

## Folder layout (when a cohort runs in this repo)

Do not create these until a named builder starts Sprint 0 (WU in TECH-SPEC). Shape only:

```text
pursuits/
  <handle>/
    LETTER.md          # A0.2
    TTPN.md            # A4.1 (after pick)
    log.md             # weekly
    research/          # A2.*
    ships/             # links + dates
```

No personal data of interviewees beyond what they agreed to store. No secrets.

---

## Session prompt (copy/paste)

```markdown
Follow pinned context. Vibe mode ON.

Goal: Run the next Academy Follow assignment from @docs/academy/PROGRAM.md
Non-negotiables: do not invent grades; assess by ships; do not impersonate a16z or the Horowitz Andreessen Academy.
Endgame: TTPN (Topic × Technology × Pain × Need) → startup or a real operator seat.
If the builder has not picked, do not skip to branding.
```

Pin: `@docs/academy/WHY.md` `@docs/academy/PROGRAM.md` `@docs/SCOPE.md`
