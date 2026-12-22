# StudyFlow Product Strategy

Updated: 2026-12-22

## Product direction

StudyFlow should not compete as another study-time tracker. Its core job is to help a learner answer:

1. What exact topic or skill is currently holding me back?
2. What evidence points to that conclusion?
3. What should I do next?
4. Which learning resource is appropriate for my grade, curriculum, and current level?
5. Did the recommended action improve the result?

Working positioning:

> StudyFlow turns test mistakes and learning records into a clear next step: identify a weak topic, choose a suitable way to study it, and check whether the gap has closed.

## Competitive reality

Studyplus already offers study logging, score trends, subject-level visualizations, material registration, and learning reports. Studyplus for School also describes teacher-distributed digital drills and unit-level progress/mastery features. Therefore, StudyFlow must not claim that study analysis, material discovery, or unit tracking are wholly unique.

The opportunity to validate is a tighter learner-facing loop that connects:
- evidence from individual test topics and mistakes;
- an explainable diagnosis with confidence and data-quality warnings;
- a recommended learning action and a resource matched to the learner's context;
- a later re-check to see whether the issue improved.

This is a hypothesis to test, not a proven market advantage.

## Target user for the first validation

Initial segment: middle- and high-school learners preparing for regular school tests who know their subject scores but are unsure which specific unit to review or what to use.

Do not expand to every learner segment until this first use case is validated.

## Product loop

### 1. Collect useful evidence
- Subject and topic/unit
- Test or practice source and date
- Questions attempted and correct, when known
- Optional confidence/understanding rating
- Optional mistake category: knowledge gap, misunderstood question, calculation/process error, careless error, or time pressure

Keep entry lightweight. Allow users to skip fields they do not know.

### 2. Diagnose cautiously
- Calculate topic-level accuracy only when denominator data is available.
- Combine repeated evidence rather than treating one low score as a permanent weakness.
- Distinguish low accuracy from low confidence.
- Show the evidence behind each finding.
- Use labels such as “review candidate” rather than definitive “weakness” when data is sparse.
- Never infer that more study time caused a higher or lower score.

### 3. Recommend an action
First recommend the type of action (relearn a concept, worked examples, targeted practice, spaced recall, or error review). Explain why it matches the observed issue.

### 4. Match learning materials
A specific book, workbook, video, or free resource should only be recommended when its grade, curriculum, topic coverage, level, price/access conditions, and source are checked. Do not invent titles or imply endorsements. Start with a small, curated catalog and expand only after validating usefulness.

### 5. Re-check
After the learner studies, prompt for a short follow-up check on the same topic. Compare the new evidence with the earlier result.

## MVP sequence

1. Add topic-level diagnostic records without breaking existing localStorage data.
2. Show evidence-backed topic review candidates and data sufficiency.
3. Add explainable study-action recommendations.
4. Build a small, verified learning-material catalog for the first supported curriculum/grade range.
5. Add a follow-up check to evaluate whether recommendations help.

## Success measures

Primary:
- Percentage of new users who enter at least one topic-level diagnostic
- Percentage who open or act on a recommendation
- Percentage who complete a follow-up check
- Change in topic-level accuracy after follow-up (descriptive, not causal proof)

Guardrails:
- Users understand why a topic was flagged.
- No misleading diagnosis from one small sample.
- No unnecessary collection of names, school names, student IDs, or other identifying data.
- Keep study records local to the device unless users explicitly opt into a clearly explained future sync feature.

## First validation task

Ask a small number of students to describe, without sharing identifying details:
- how they currently find the unit they should review;
- how they choose a workbook/video/other material;
- what makes a recommendation trustworthy;
- whether they would complete a short topic-level check.

Do not ask for grades, school names, or screenshots containing personal identifiers.

## Monetization principle

Do not add ads or paid features before there is evidence that the product reliably helps users. First prove that learners return, act on recommendations, and find the next-step guidance useful. Any future monetization must be transparent and must not bias educational recommendations toward paid materials.
