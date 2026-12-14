# Lesson style guide (Curriculum v0.3, draft)

Builds on the NSS course (`undercurremt/NSS`), but it is a different kind of course. NSS teaches the biology of the body.
This course teaches what happens to people in an organisation: which conditions of work the nervous system registers,
which states they produce, and how those states show up in attention, behaviour, relationships and teams.
Its field is organisational psychology seen through the nervous system.

Reference lesson: `part-01/lesson_003_challenge_or_threat.md`.

## Purpose: a course that teaches

The reader wants to learn the material, get used to working with it and make it his own, so that he can later read
real situations through it and speak about it. Every lesson is written as teaching, not as a review of research:

- **The text carries the explanation; research supports it.** Write „изследванията показват … [n]“. Name a researcher
  only when the name matters (a model known by its author, such as Karasek's model). No paragraph is built as
  „X и колеги показват Y“.
- **Interpretation is part of the lesson and is always marked.** What a mechanism shows about people, and the logic of
  why it exists, is the core of the course. Where the text goes beyond what is established, it says so: *Тук тълкуваме.*
  or *Този раздел е тълкувание.*
- **Practice is part of the lesson.** Every lesson ends with situations to read and questions that ask the reader to
  apply the mechanism, not to repeat the text.

## The common thread: the safety evaluation and its six dimensions

The core of the course is the evaluation of safety that the nervous system makes all the time (NSS 014, neuroception).
At work this evaluation has six dimensions, listed in `curriculum.yaml`:

1. **справяне** — „Ще се справя ли?“: demands against resources;
2. **влияние** — „Мога ли да влияя?“: whether one's actions change the course of things;
3. **предвидимост** — „Знам ли какво предстои?“: what will happen and when;
4. **безопасност сред хората** — „В безопасност ли съм сред тези хора?“: evaluation, status, belonging, trust;
5. **смисъл** — „Има ли смисъл?“: whether effort leads to something and is rewarded fairly;
6. **спиране** — „Ще мога ли да спра?“: whether mobilisation can end and the body can recover.

The questions are short labels, not a description of what the nervous system does: it does not ask anything, it
evaluates conditions. The text says „нервната система оценява …“, and uses the question only as the name of the
dimension. The dimensions reinforce each other (uncertainty reduces influence and makes evaluation more threatening);
lessons show these links where they matter.

Every lesson opens with „Къде сме“: two or three sentences that connect it to the earlier lessons and name the
dimension or dimensions it is about.

## Logic, not metaphors

The course traces the logic of what happens through practical examples and real biology, not through metaphors.
No images such as „залогът на тялото“, „тялото пита“, „спирачка“, „котва“, „батерия“. Say what is evaluated, which state
follows and what that state does. Where an ordinary word is needed for a precise idea (for example „какво е заложено“
for the stakes of a situation), use it in its plain meaning.

## The body: states, not anatomy

The states are the vocabulary of the course and cannot be left out: safety, mobilisation, defensive mobilisation,
withdrawal and shutdown, the blended states such as play (NSS Part III). Describe what state a person is in, how it is
felt and what it does to attention and behaviour.

Do not go into anatomy or physiology: no nerves, hormones, blood vessels, brain regions or time courses of chemicals.
One sentence that a difference is measurable in the body, plus a link to the NSS lesson, is enough. Where a lesson maps
research findings onto the polyvagal states and the research does not use that language, say that the mapping is ours.

## Skeleton

```markdown
# Lesson NNN — English Title

**Основна концепция:** …  
**Основа от NSS:** NSS 016 — Sympathetic Mobilization, …   (links to the NSS lessons)  
**Предпоставки:** Lessons NNN — Title, …        (omit if none)  
**Свързани уроци:** Lessons NNN, NNN             (omit if none)

---

> **Водещ въпрос:** …?

**Къде сме.** Connection to earlier lessons; the dimension(s) the lesson is about.

## 1. …        (a concrete work situation that the usual explanation does not explain)
## 2. …        (the mechanism: what is registered, which state it produces, what that state does)
## 3. …        (the logic: why it works this way; marked as interpretation where it goes beyond the evidence)
## 4. Какво решава …   (the conditions that decide direction and strength; facts, not advice)
## 5. Какво ни показва това за хората   (interpretation, marked: reading behaviour through the mechanism)
## 6. Как да го разпознаеш   (what it looks like from outside and how it is felt from inside)
## 7. Какво да не бъркаме    (real misconceptions, including how the behaviour is usually read)
## 8. Упражнение: прочети ситуацията   (one situation solved step by step, two with the reading in <details>)
## 9. Провери се             (4–6 questions that ask to apply, predict or tell apart; answers in <details>)

## Накратко      (3–5 sentences that answer the guiding question)

**Следва:** Lesson NNN — Title. One-sentence teaser.

---

## Източници
```

Section headings 1–3 are written for each lesson. The order may change where the material needs it, but no lesson
leaves out the situation, the interpretation, the exercise or the application questions.

## Situations and examples

- Situations come from real organisational life: teams, incidents, releases, reviews, reorganisations, managers,
  meetings, chat, AI tools. They are illustrations, never „the cause“.
- The cause is always a condition the nervous system registers (loss of control, evaluation, uncertainty, effort that
  changes nothing), not a person or a role. No „лошият мениджър“, no „токсичният колега“.
- In exercises, the solved situation shows the reading step by step: what is at stake, what the person has, which state,
  what follows. The other two are for the reader to try first.

## Language

- **No buzzwords.** No „регулирай се“, „регулиран лидер“, „токсичен“, „wellbeing“, „resilience“ as slogans.
  „Регулация“ only in its strict biological sense.
- Plain Bulgarian first, the English term once in parentheses where it helps: „предизвикателство (challenge)“.
- Precise language: what a person does and feels, not figures of speech.
- Prose. Lists only where the reader compares or scans.

## Evidence

- Say plainly what kind of study a claim rests on when it matters: laboratory experiment, long-term study of the same
  people, survey at one point in time. A link found in a survey is not a cause.
- Certainty in words, once: „това е добре установено“, „това е вероятно, но не е доказано“, „това е спорно“.
- **Artificial intelligence** appears mainly as an illustration of the mechanisms. Research on AI at work is young and
  changes fast: say so where a claim rests on it, and never build a lesson's core on it.
- No polyvagal debate. The states are used as the language of observation.

## What the course does not do

- **No advice, no self-help, no recommendations.** Section 4 names the conditions that change a mechanism, as findings.
  Interpretation explains behaviour; it does not prescribe it. Interventions get their own part later (Part XI).
- No diagnosis, no therapy. Where a lesson touches on states that can need professional help (burnout, prolonged
  exhaustion, sleep), one sentence says when to turn to a doctor or specialist.

## Unchanged from NSS

Answers hidden in `<details>`, cross-references by the numbers in `curriculum.yaml`, sources with full bibliographic
data and verified DOI, cited as [1] at most once per paragraph, headings in Bulgarian. Length follows the content,
roughly 1,500–2,500 words with the exercises; never padded.
