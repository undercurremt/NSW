# Lesson style guide (Curriculum v0.4)

Builds on the NSS course (`undercurremt/NSS`), but it is a different kind of course. NSS teaches the biology of the body.
This course teaches what happens to people in an organization: which conditions of work the nervous system registers,
which states they produce, and how those states show up in attention, behavior, relationships and teams.
Its field is organizational psychology seen through the nervous system.

The course is written in English (American spelling). Reference lesson: `part-01/lesson_003_challenge_or_threat.md`.

## Purpose: a course that teaches

The reader wants to learn the material, get used to working with it and make it their own, so that they can later read
real situations through it and speak about it. Every lesson is written as teaching, not as a review of research:

- **The text carries the explanation; research supports it.** Write "research shows … [n]". Name a researcher only
  when the name matters (a model known by its author, such as Karasek's model). No paragraph is built as "X and
  colleagues show Y".
- **Interpretation is part of the lesson and is always marked.** What a mechanism shows about people, and the logic of
  why it exists, is the core of the course. Where the text goes beyond what is established, it says so: *Here we
  interpret.* or *This section is interpretation.*
- **Practice is part of the lesson.** Every lesson ends with situations to read and questions that ask the reader to
  apply the mechanism, not to repeat the text.

## The common thread: the safety evaluation and its six dimensions

The core of the course is the evaluation of safety that the nervous system makes all the time (NSS 014, neuroception).
At work this evaluation has six dimensions, listed in `curriculum.yaml`:

1. **coping** — "Will I cope?": demands against resources;
2. **influence** — "Can I influence this?": whether one's actions change the course of things;
3. **predictability** — "Do I know what's coming?": what will happen and when;
4. **safety among people** — "Am I safe with these people?": evaluation, status, belonging, trust;
5. **meaning** — "Is there a point?": whether effort leads to something and is rewarded fairly;
6. **stopping** — "Will I be able to stop?": whether mobilization can end and the body can recover.

The questions are short labels, not a description of what the nervous system does: it does not ask anything, it
evaluates conditions. The text says "the nervous system evaluates …", and uses the question only as the name of the
dimension. The dimensions reinforce each other (uncertainty reduces influence and makes evaluation more threatening);
lessons show these links where they matter.

Every lesson opens with "Where we are": two or three sentences that connect it to the earlier lessons and name the
dimension or dimensions it is about.

## Logic, not metaphors

The course traces the logic of what happens through practical examples and real biology, not through metaphors.
No images such as "the body's stakes", "the body asks", "brake", "anchor", "battery". Say what is evaluated, which state
follows and what that state does. Where an ordinary word is needed for a precise idea (for example "what is at stake"),
use it in its plain meaning.

## The body: states, not anatomy

The states are the vocabulary of the course and cannot be left out: safety, mobilization, defensive mobilization,
withdrawal and shutdown, the blended states such as play (NSS Part III). Describe what state a person is in, how it is
felt and what it does to attention and behavior.

Do not go into anatomy or physiology: no nerves, hormones, blood vessels, brain regions or time courses of chemicals.
One sentence that a difference is measurable in the body, plus a link to the NSS lesson, is enough. Where a lesson maps
research findings onto the polyvagal states and the research does not use that language, say that the mapping is ours.

## Skeleton

```markdown
# Lesson NNN — Title

**Core concept:** …  
**Foundation in NSS:** NSS 016 — Sympathetic Mobilization, …   (links to the NSS lessons)  
**Prerequisites:** Lesson NNN — Title, …        (omit if none)  
**Related lessons:** Lessons NNN, NNN           (omit if none)

---

> **Guiding question:** …?

**Where we are.** Connection to earlier lessons; the dimension(s) the lesson is about.

## 1. …        (a concrete work situation that the usual explanation does not explain)
## 2. …        (the mechanism: what is registered, which state it produces, what that state does)
## 3. …        (the logic: why it works this way; marked as interpretation where it goes beyond the evidence)
## 4. What decides …   (the conditions that decide direction and strength; facts, not advice)
## 5. What this shows us about people   (interpretation, marked: reading behavior through the mechanism)
## 6. How to recognize it   (what it looks like from outside and how it is felt from inside)
## 7. What not to confuse    (real misconceptions, including how the behavior is usually read)
## 8. Exercise: read the situation   (one situation worked step by step, two with the reading in <details>)
## 9. Check yourself             (4–6 questions that ask to apply, predict or tell apart; answers in <details>)

## In brief      (3–5 sentences that answer the guiding question)

**Next:** Lesson NNN — Title. One-sentence teaser.

---

## Sources
```

Section headings 1–3 are written for each lesson. The order may change where the material needs it, but no lesson
leaves out the situation, the interpretation, the exercise or the application questions. In Part XI, section 4 is
"What the research shows".

## Situations and examples

- Situations come from real organizational life: teams, incidents, releases, reviews, reorgs, managers, meetings,
  Slack, 1:1s, on-call, AI tools. They are illustrations, never "the cause". They should sound like ordinary
  corporate English, not like a translation.
- The cause is always a condition the nervous system registers (loss of control, evaluation, uncertainty, effort that
  changes nothing), not a person or a role. No "bad manager", no "toxic colleague".
- In exercises, the worked situation shows the reading step by step: what is at stake, what the person has, which
  state, what follows. The other two are for the reader to try first.

## Language

- **No buzzwords.** No "regulate yourself", "regulated leader", "toxic", "wellbeing" or "resilience" as slogans.
  "Regulation" only in its strict biological sense or in the titles of NSS lessons and sources.
- **"Nervous system" explains; it does not label.** Keep it out of the course title, lesson titles and section headings,
  where "people" or "we" does the work. In the text, use it where it says why something happens.
- Plain words first; a technical term once, explained, where it helps.
- Precise language: what a person does and feels, not figures of speech.
- Prose. Lists only where the reader compares or scans.

## Evidence

- Say plainly what kind of study a claim rests on when it matters: laboratory experiment, long-term study of the same
  people, survey at one point in time. A link found in a survey is not a cause.
- Certainty in words, once: "this is well established", "this is likely but not proven", "this is disputed".
- **Artificial intelligence** appears mainly as an illustration of the mechanisms. Research on AI at work is young and
  changes fast: say so where a claim rests on it, and never build a lesson's core on it.
- No polyvagal debate. The states are used as the language of observation.

## What the course does not do

- **No advice, no self-help, no recommendations** in Parts I–X. Section 4 names the conditions that change a
  mechanism, as findings. Interpretation explains behavior; it does not prescribe it. Interventions and the evidence
  on them have their own part (Part XI).
- No diagnosis, no therapy. Where a lesson touches on states that can need professional help (burnout, prolonged
  exhaustion, sleep), one sentence says when to turn to a doctor or specialist.

## Unchanged from NSS

Answers hidden in `<details>`, cross-references by the numbers in `curriculum.yaml`, sources with full bibliographic
data and verified DOI, cited as [1] at most once per paragraph. Length follows the content, roughly 1,500–2,500 words
with the exercises; never padded.
