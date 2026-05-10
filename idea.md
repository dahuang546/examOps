# A Survival Workflow for Useless but High-Credit Courses

> **Disclaimer: This is 100% exam-oriented garbage.**
>
> I absolutely **loathe** exam-oriented education. This workflow is something I personally despise but was forced to build because I need a decent GPA for **studying abroad**. If you're aiming for **graduate school recommendation (保研)** and need a sky-high GPA, this might not be aggressive enough—but the underlying logic is still worth learning.
>
> The goal is simple: **spend the least amount of time scoring a decent grade**, so you can free up your life for things you actually care about.

---

## Philosophy: University Exams Are an Information War

You don't win by being the smartest. You win by **knowing exactly what will be tested** and **training your output** to match what the grader wants to see. Efficiency beats perfection.

---

## Step 1: Intelligence Gathering (Do This Manually)

Before touching any book, your mission is to **lock down the scope**.

- Ask the professor directly: What are the key chapters? What topics are off-limits?
- Befriend the students who actually pay attention in class—they know what the professor emphasizes.
- Get your hands on **any** past exam papers, syllabus hints, or "review sessions."

> ⚠️ **Why manual?** Because if you let AI handle this step, it will mark *everything* as "important." That defeats the entire purpose of minimizing workload. You need ruthless human judgment to separate the signal from the noise.

---

## Step 2: Acquire Training Data (a.k.a. Practice Problems)

Exams are not about understanding—they are about **output production**. You don't need to deeply "get" the material; you need to be able to **write the correct answer** when you see the prompt.

- If the professor provides past papers: great, use them.
- If not: **scrape exams from other universities** for the same course. Professors are lazy. Very few create original questions from scratch. Especially in classic/fundamental courses, question types and patterns are highly transferable across schools.

This is where **web scraping** comes in.

---

## Step 3: Let OpenClaw (龙虾) Curate Your Battle Plan

Feed the scraped problems into OpenClaw, but **constrain it with the prioritized scope** you gathered in Step 1.

Tell it:
> "Here is what I know will be tested (Step 1). Here are 500 problems I scraped (Step 2). Organize these problems into a review plan that focuses **only** on my confirmed high-priority areas. Skip the noise."

The output should be:
- A condensed review outline hitting only the key areas
- A curated set of practice problems organized by priority

---

## Step 4: Brute-Force Output Training

Now you drill. Use the curated outline and problem set from Step 3.

- Read the prompt. Generate your answer.
- Compare your output against the model answer or AI feedback.
- If you're aiming for a high A: be strict. Your output should match the expected format, terminology, and structure as closely as possible.
- If you just need a decent passable grade: aim for correctness and completeness, but don't obsess over perfection.

Repeat until generating the correct output becomes muscle memory.

---

## Summary

| Phase | Action | Tool / Method |
|-------|--------|---------------|
| 1. Scope | Identify exactly what will be tested | **Human intelligence** (ask professors, top students) |
| 2. Source | Collect practice problems | **Web scraping** (other universities' exams) |
| 3. Curate | Filter & organize problems by priority | **OpenClaw** + human-validated scope |
| 4. Drill | Train output until it's automatic | Repeated practice with self-/AI-review |

**Efficiency is the point. Not learning. Not enlightenment. Just reclaiming your time.**
