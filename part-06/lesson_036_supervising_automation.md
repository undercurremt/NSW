# Lesson 036 — Supervising Automation

**Core concept:** Supervising automation  
**Foundation in NSS:** [NSS 061 — Habituation and Sensitization](https://undercurremt.github.io/NSS/#/part-07/lesson_061_habituation_and_sensitization), [NSS A13 — The Prefrontal Cortex](https://undercurremt.github.io/NSS/#/appendix/A13_the_prefrontal_cortex)  
**Prerequisites:** Lesson 032 — Mental Effort and Fatigue  
**Related lessons:** Lessons 020, 021, 035, 039

---

> **Guiding question:** Why is checking work done by a machine harder on attention than it looks, and why do people start trusting it without checking?

**Where we are.** In Lesson 020 we saw what happens to learning when the tool thinks for us. This lesson looks at another side of the same thing: what happens to **attention** when a person's job is to check the machine's work. Two dimensions are involved. **Influence**, because the person no longer does things but only watches them. And **coping**, because supervision looks easy but is one of the hardest tasks for attention.

## 1. The code review

A team starts using an AI tool that writes much of its code. The experienced developers' work changes: instead of writing, they review. In the first weeks they review carefully, find errors, fix them. After three months the tool rarely makes mistakes. Reviews get faster and faster. One day a bug in payment processing reaches production; the code went through two reviews. Both reviewers say the code "looked fine".

The usual explanation is carelessness. But both are experienced and conscientious. Something in the task itself made the error hard to catch.

## 2. The mechanism: vigilance is hard, and trust is learned

**Attention declines over time.** During the Second World War it was noticed that radar operators missed more and more signals toward the end of their watch. To study this, a psychologist created a simple test: a pointer, like a clock hand, moves in small steps and occasionally makes a double step [1]. The task is to notice the double steps, which are rare and unpredictable. Detection drops noticeably within the first half hour. This vigilance decrement is one of the most robust findings in attention research.

**Vigilance is not easy.** For a long time monitoring tasks were thought to be light, with the decline coming from insufficient stimulation, that is, from boredom. A review of decades of research concludes the opposite [2]. People rate the workload of vigilance tasks as high. Brain measures and subjective ratings show that monitoring requires hard mental work and is stressful. Waiting for a rare event when you don't know when it will come is exhausting.

**Trust in automation is learned.** A review of research on working with automated systems describes two related phenomena [3]. The first is **complacency**: when automation is reliable, people gradually monitor it less, especially when they have other tasks too. The second is **automation bias**: people accept the system's recommendation and miss errors it did not flag, or follow a wrong recommendation even though they have information that contradicts it. Both occur in novices and in experts. They do not disappear with simple practice, and the bias cannot be prevented by training or instructions alone.

**The irony.** As early as 1983, what the author called the **ironies of automation** were described [4]. The better automation works, the less often the human practices the skills they will need when it fails. And when it fails, they are expected to take over at exactly the hardest and most unusual moment. Automation does not remove difficulties for the human. It concentrates them in the rare moments when the human is least prepared.

## 3. The logic: attention learns from experience

*Here we interpret.* Why do good, conscientious people miss the machine's errors?

First, monitoring requires attention without **influence**. The person does nothing; they only wait. The nervous system receives a demand for constant readiness but gets no feedback from its own actions. This is hard precisely because there is nothing to do (Lesson 035, Lesson 005).

Second, the nervous system **learns**. In NSS 061 we saw habituation: when something repeats without consequences, the reaction to it weakens. When the machine is right a hundred times, the nervous system learns that checking yields nothing. This is a correct evaluation of experience so far. The predicting brain (NSS 002 and 042) forecasts that next time will be fine too. Attention decreases without the person deciding to decrease it.

Third, the machine's errors are **rare**. The nervous system is built to detect changes and unusual signals. The rarer the signal, the harder it is to maintain readiness for it [1, 2].

Fourth, if the person no longer does the work themselves, their **skills** for judging it weaken [4]. A developer who no longer writes that kind of code finds it harder to see when it is wrong.

That is why missing errors during supervision is not carelessness. It is the predictable result of a task that requires constant attention to rare events, without influence, and in which experience systematically teaches that checking is unnecessary.

## 4. What decides how reliable supervision is

**How reliable the machine is.** Paradoxically, the more reliable it is, the less closely it is monitored [3].

**How long monitoring lasts.** Vigilance declines over time, especially after the first half hour [1].

**What other tasks there are.** Complacency is stronger when the person has other tasks competing for their attention [3].

**How active the involvement is.** Supervision in which the person only approves is weaker than supervision in which they have to do something: explain, predict, check a specific element.

**How much the skills are practiced.** If the person still sometimes does the work themselves, they keep the skills with which to judge the machine [4].

**How the error shows up.** An error the machine flags as uncertain is noticed more easily than one presented with the same confidence as correct answers.

## 5. What this shows us about people

*This section is interpretation: we apply the mechanism to behavior we see every day.*

**"Human in the loop" is not a guarantee.** Putting a person in place to approve the machine's work looks like protection. But if the task is only approval, their attention will decline in a predictable way.

**Reviewing is more tiring than it looks.** People whose work has turned into checking generated content are often surprised at how tiring it is. Monitoring is hard work [2].

**Trust grows unnoticed.** Nobody decides to stop checking. Checking just gets faster with every week the machine is right.

**Errors are left for the rare, hard moments.** What the machine does well becomes less and less the human's domain. What it does badly is the most unusual, that is, exactly what the human is least prepared for [4].

**Experts are not protected.** Automation bias occurs in experts too [3]. Experience helps in judging the work but does not stop attention from declining.

## 6. How to recognize it

From the inside, reduced attention during supervision feels like confidence that "everything looks fine", reviewing faster over time, difficulty staying on details, boredom mixed with tension, and surprise when an error slips through.

From outside it shows as short reviews, approvals without comments, rarely overriding machine recommendations, loss of the skills to do the work by hand, and errors that pass through several levels of checking.

## 7. What not to confuse

**"Monitoring is easy work."** Research shows that it requires hard mental work and is stressful [2].

**"Misses are due to carelessness."** Complacency and automation bias occur in conscientious people and in experts [3].

**"It's enough to train people to pay attention."** Training and instructions alone do not prevent the bias [3].

**"The better the machine, the less risky supervision is."** The less often the machine errs, the less closely it is monitored and the less prepared the human is when it does err [3, 4].

## 8. Exercise: read the situation

For each situation, ask: what does the nervous system learn from experience; how frequent are the errors; what influence does the person have; are they practicing their skills; how long does monitoring last.

**Situation 1 (worked).** The developers from the start of the lesson. After three months with a reliable tool, reviews become fast, and a payments bug passes through two reviews.

*Reading.* Their work has turned from doing into monitoring, so their influence has decreased. The tool was right in the vast majority of cases, so their nervous systems learned that checking rarely yields anything. This is a correct evaluation of experience, but it reduces attention without a conscious decision. The error is rare, exactly the kind of signal that is most easily missed. The two reviews are not independent: both reviewers learned the same thing from the same experience. Moreover, as they write less of that kind of code, their skills for spotting errors in it gradually weaken. The miss is not carelessness but a predictable result of the task.

**Situation 2.** A bank uses a system that flags suspicious transactions. Analysts review the flagged ones and confirm or reject them. The system is right 98% of the time. Management notices that analysts confirm almost everything, and review time has dropped below a minute.

<details>
<summary>Your reading first, then open</summary>

With 98% correct flags, the analysts' experience teaches that confirming is almost always right. Complacency and automation bias are predictable. The two percent in which the system errs are rare signals, exactly the ones that get missed. The short review time is not laziness but a sign that the nervous system has stopped expecting anything different. Supervision here looks like protection but works less and less.

</details>

**Situation 3.** An infrastructure team has automatic failover that has worked for two years. When it fails for the first time at three in the morning, the on-call engineer cannot remember how to do the manual failover and loses an hour searching for the runbook.

<details>
<summary>Your reading first, then open</summary>

This is an irony of automation. The better automatic failover worked, the less often the engineers did it manually, so their skills weakened. The failure comes at the hardest moment: unusual, at night, under pressure. The human is expected to take over exactly when they are least prepared. The problem is not the engineer but the fact that automation concentrated the difficulty in the rare moments.

</details>

## 9. Check yourself

<details>
<summary>1. What is the vigilance decrement, and when does it appear in the classic test?</summary>

The decline in detecting rare signals during prolonged monitoring. In the classic test it is noticeable within the first half hour.

</details>

<details>
<summary>2. Why is monitoring not easy work, according to the review of research?</summary>

Because people rate its workload as high, and brain and subjective measures show that it requires hard mental work and is stressful.

</details>

<details>
<summary>3. What is the difference between complacency and automation bias?</summary>

Complacency is a gradual reduction in monitoring a reliable system. Bias is accepting the system's recommendation: missing errors it did not flag, or following a wrong recommendation despite contradicting information.

</details>

<details>
<summary>4. What is an irony of automation?</summary>

The better automation works, the less often the human practices the skills they will need when it fails. And when it fails, they have to take over at the hardest moment, when they are least prepared.

</details>

<details>
<summary>5. A manager says: "We'll add another reviewer so there are no errors." Why might that not be enough?</summary>

Because both reviewers learn from the same experience that the machine rarely errs, and their attention declines in a similar way. The reviews are not independent. Automation bias affects groups too, not only individuals.

</details>

## In brief

Monitoring work done by a machine looks easy, but it requires constant readiness for rare events, without influence and without feedback from one's own actions. Research shows that vigilance declines within half an hour and that monitoring is hard, stressful work. When the machine is reliable, the nervous system learns that checking rarely yields anything, and attention decreases without a conscious decision. This leads to complacency and automation bias, which occur in experts too and do not disappear with training. The irony is that the better the automation, the less prepared the human is in the rare moments when it fails.

**Next:** Lesson 037 — Thinking Under Pressure. What changes in judgment, memory and decisions when the body is mobilized.

---

## Sources

1. Mackworth NH (1948). The breakdown of vigilance during prolonged visual search. *Quarterly Journal of Experimental Psychology*, 1(1), 6–21.
2. Warm JS, Parasuraman R, Matthews G (2008). Vigilance requires hard mental work and is stressful. *Human Factors*, 50(3), 433–441. DOI: [10.1518/001872008X312152](https://doi.org/10.1518/001872008X312152)
3. Parasuraman R, Manzey DH (2010). Complacency and bias in human use of automation: an attentional integration. *Human Factors*, 52(3), 381–410. DOI: [10.1177/0018720810376055](https://doi.org/10.1177/0018720810376055)
4. Bainbridge L (1983). Ironies of automation. *Automatica*, 19(6), 775–779. DOI: [10.1016/0005-1098(83)90046-8](https://doi.org/10.1016/0005-1098(83)90046-8)
