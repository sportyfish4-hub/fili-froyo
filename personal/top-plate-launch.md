# Top Plate — launch plan

**Status: submitted to the App Store, awaiting review.** First thing you've ever
shipped. That's the fact worth protecting this semester.

> Written without access to the codebase. Anything about current app behavior is
> marked ASSUMPTION — correct it and the plan still holds.

---

## What it is, stated correctly

Top Plate ranks **your own cooking** — a personal top 10 of meals you made.
Ten slots. Adding an eleventh means cutting one.

Earlier this was compared to Beli. That comparison is void and worth burying,
because it produces the wrong roadmap. Beli ranks restaurants. Paprika, Whisk
and AnyList store recipes but none of them rank. Nobody is ranking home cooking.
The space is genuinely more open than it first looked.

The forced-cut mechanic is the best thing in the product. Scarcity is what makes
a list mean something, and it's the reason the output is shareable at all. Don't
let it get softened into "favorites."

---

## The actual risk: input frequency

Restaurant ranking works because people eat out constantly. Home cooking is
maybe six memorable meals a month — call it 1.5 a week, mostly repeats of things
you already make.

That's below the rate at which a utility app becomes a habit. The failure mode
is specific and fast: someone ranks four dinners in week one, has nothing new to
add in week two, and forgets the app by week three.

**Every fix below is the same fix: stop making "open the app" depend on "cooked
something new and memorable."** Three ways to do that.

### Fix 1 — Backfill on day one (solves zero-state too)

You don't have to wait for new meals. Everyone already has a top 10 in their
head. The first session harvests it.

### Fix 2 — Make repeats the feature

The chicken bowl climbing from #8 to #3 *is* the story of home cooking, and
nobody has built for it. Re-ranking an existing dish should be a first-class
action, not a duplicate entry.

Concretely: a dish is a persistent object with a history. Each cook is a dated
entry with a score and an optional note ("less lemon, more heat — best one yet").
The dish's card shows the line going up. One dish you make twenty times becomes
twenty reasons to open the app instead of one.

This is the strongest of the fixes. It converts your weakness — repetition —
into the thing the product is about.

### Fix 3 — Attach the recipe to the rank

A ranked meal you can't recook is a memory. One with notes attached is a reason
to open the app on a Tuesday when you're deciding what to make. That turns the
app from a logbook into a reference, and references get opened without new input.

Doesn't need to be a full recipe manager. Ingredients and a few lines of notes
per dish is enough, and it's the natural home for "what I did differently."

---

## Zero state — the unanswered question, answered

ASSUMPTION: first open currently shows an empty top 10.

Don't ship ten empty slots. Ten empty slots read as a chore list — it tells a
new user they owe you nine more meals before this is worth anything, and the
scarcity mechanic (the good part) reads as homework instead of a game.

**One question instead:**

> *What's the best thing you've cooked this year?*

One text field. They type "carbonara." It lands at **#1**, and the screen
immediately shows a real, complete, shareable card: a list of one, with them at
the top of it.

Then: *"What else belongs on this list?"* — and let them ride the momentum. Most
people will put in four to seven in that first sitting, because ranking things
you already love is fun and takes no effort. Slots 2–10 stay visible but ghosted,
so the goal is legible without being a debt.

Two rules for that first screen:
- **The list is valid at any length.** A top 3 is a real top 3. Never gate the
  share card, or any feature, on reaching ten.
- **Never show an empty social feed.** ASSUMPTION: there's a friends surface. If
  a user has zero friends on the app, that tab shouldn't exist yet — hide it
  until they have one. An empty feed is the strongest possible signal that
  nobody is here.

**Does the app work for someone with zero friends on it?** It has to, and the
answer is yes if the single-player loop is: rank → see your list → share the
card. Solo utility first, social as an upgrade. Anything that only pays off with
friends attached is a week-two feature, not a week-one one.

---

## The growth loop is the card, not the app

The only inherently shareable object here is the finished top-10 card. "My top
10 meals I cooked this year" is a format people already post — it's a screenshot
and a TikTok, not an app pitch. Nobody shares "I downloaded a cooking app."

Which means: **export quality is a launch blocker, not polish.**

- The card has to look good on an IG story and in a group chat at thumbnail size.
- It carries the name and a way to find the app. A beautiful card nobody can
  trace back is free marketing for nobody.
- One tap from the list to the card. Any friction here kills the loop.

If you fix one thing before approval, fix this.

---

## Instrumentation — do this before launch or the gates below are meaningless

You need to be able to answer, in ten seconds: **how many distinct people added
an entry in the last 7 days?**

Minimum viable: installs, first-entry completion rate, entries per user per week,
7-day and 21-day return rate, share-card taps. Any of the free analytics SDKs
covers it in an afternoon.

Without this you'll be guessing at the retention gate, and a gate you can't
measure is a gate you'll argue your way past.

---

## First 100 users

Not "posted on the App Store." The first 100 have to be people you can name or
reach through one specific channel.

**Tier 1 — 30 people you text personally.** Individually, not a broadcast.
"I built this, it's live, tell me if it's stupid." Highest conversion you will
ever have. Do this the day it approves.

**Tier 2 — the format, not the app.** Post the card as content. "Ranking every
meal I cooked this month" is a video that works on its own merits on TikTok and
Reels. This is the one place your paid-social and organic experience is directly
transferable — you already know how to make a hook work. The app is the payoff,
not the premise.

**Tier 3 — communities that already post what they cooked.** r/MealPrepSunday,
cooking Discords, Facebook cooking groups. Rules: participate before you post,
lead with your own list, never lead with a download link. Reddit will eat you
alive for a launch post and correctly so.

**Tier 4 — campus.** You and Sophie have real ground-game reach at UF. Weakest
tier though, and worth being honest about: dorm students with a shared kitchen
are not the core user. Someone who cooks four-plus times a week is. Off-campus
juniors and seniors, grad students, the fitness-and-meal-prep crowd.

100 real users is enough to learn everything. Don't chase 1,000.

---

## The retention gate — set now, before you have feelings about it

| Checkpoint | Metric | Bar |
|---|---|---|
| Launch week | Installs from your own push | 100 |
| Day 1 | Share of installs that finish a first entry | 60% |
| **Week 3** | **Distinct people who added an entry in the last 7 days** | **25** |
| Week 6 | People with 5+ total entries | 15 |

**Week 3 is the one that matters.** It's the frequency question, measured.

- **25+** → the loop works. Push growth, build Fix 2 and Fix 3 properly.
- **10–24** → the loop half-works. Product problem, not a marketing problem.
  Build repeats-as-a-feature and recipe notes. Do not spend a dollar on ads.
- **Under 10** → frequency killed it, as feared. That's not a failure, it's a
  finding, and it's exactly the kind of thing you've never stayed around long
  enough to learn. Two options, decided at the Oct 24 gate, in writing: rebuild
  around Fix 2 as the core, or park it with a post-mortem the same way as FILI.

**Marketing harder is not on the list of responses to a week-3 miss.** If people
who already downloaded it don't come back, more downloads is a more expensive
version of the same result.

---

## Sequence — scoped to 5–6 hrs/week

School is ~37 hrs/week (BFI at 3/day). That's the constraint, so this is trimmed
to what actually fits. Front-load the one-time work, then hold a light weekly
rhythm.

**Weeks 1–2 — ~10 one-time hours, before and at approval**
- [ ] Instrumentation in and verified on your own device (~2–3 hrs). Do this
      first. Without it the week-3 gate is unmeasurable and you'll argue past it.
- [ ] Zero-state = one question, not ten empty slots (~2 hrs)
- [ ] Share card readable at thumbnail size, carries the name (~2 hrs)
- [ ] Friends surface hidden at zero friends (~30 min)
- [ ] Write the list of 30 Tier-1 names before you need it (~20 min)
- [ ] **30 texts, one at a time, the day it approves** (~1 hr). Highest-return
      hour in this entire document. Do not batch it into a broadcast.

**Weeks 3–14 — ~4–5 hrs/week**
- [ ] 2–3 format-first videos a week (~2 hrs). The card is the content; "ranking
      every meal I cooked this month" works as a video on its own merits. Not app ads.
- [ ] Talk to five people who stopped using it (~1 hr, once, around week 3).
      Worth more than the analytics dashboard.
- [ ] Numbers into `personal/weekly-log.md` every Sunday (~5 min)
- [ ] Small fixes only. Whatever's left.

**Deferred to winter break — deliberately, not by accident**
- Repeats-as-a-feature (Fix 2) and recipe-attach (Fix 3) are multi-day builds.
  They do not fit in a 5-hour week around BFI, and half-building them in October
  is worse than not starting.
- Break is ~3 weeks with no school. Build then — and by then the week-3 and
  week-6 numbers plus five user conversations will tell you which version to
  build, instead of guessing now.

Fall is launch, measure, talk to users. Winter is fix.

---

## The point

You've been rewarded for starting and never for staying. Top Plate's real value
this semester isn't revenue — it's the first chance to run something past the
part where it stops being fun and find out what's on the other side. The week-3
number will probably be disappointing. Staying anyway, and fixing the product
instead of the marketing, is the whole exercise.
