# TNPSC CTS — Mechanical Engineering Practice Portal

A mobile-first, syllabus-led practice portal for TNPSC Combined Technical Services (Mechanical Engineering).

## Learning structure

**Exam → Paper → Unit → Chapter → Subtopic → Practice Set**

The interface is data-driven. The unit registry points to a syllabus catalog, and each subtopic resolves to its own question-bank file.

## User journey

1. Open a syllabus unit from the unit dashboard.
2. Browse its chapters or search by chapter/subtopic name.
3. Open one subtopic. Previous/Next topic navigation is available without combining question banks.
4. Choose an independent Practice Set or the separate Previous-Year Questions (PYQs) collection.
5. Complete the session using the question navigator, answer options, Clear response, Mark for review, Previous and Save & Next.
6. Submit to view score, accuracy, correct/incorrect/unanswered totals, and question-wise explanations.
7. Return to the subtopic, review incorrect responses, or inspect a saved attempt from history.

Home, Back and clickable breadcrumbs are available throughout the learning flow. Leaving an active session asks for confirmation so responses are not discarded unintentionally.

## Question-bank rules

- Every subtopic is independently selectable and owns its own question bank.
- Subtopic practice never mixes questions from other subtopics.
- A practice set targets **30 questions by default**, but 30 is neither a minimum nor a forced count. Never repeat or lightly reword questions to reach the target; publish only the number of distinct, syllabus-relevant questions the subtopic supports. Additional sets can be added when genuinely new coverage is available.
- Verified Previous-Year Questions are stored separately in `pyq_sets`. Newly authored practice questions must not be labelled as PYQs.
- Unit-level and full-syllabus mock tests should only be exposed when curated mixed sets and their complete test flow are implemented.
- Each question has four options and a zero-based correct-answer index (0–3). Explanations and source/year details should be provided when verified.
- Distractors must be technically plausible and drawn from the same topic or neighbouring concepts. Avoid unrelated or obviously false choices.
- Keep options parallel in grammar, specificity and approximate length; the correct answer must not stand out because it is longer or more detailed.
- Calculation distractors should reflect realistic arithmetic or formula-selection errors and use consistent units.
- Each stem must have one unambiguous best answer. The explanation must support the keyed answer; correct answer positions should be balanced across a set without a fixed visible pattern.

## Data layout

```
data/
  units.json
  question-bank.schema.json
  unit-x-topic-catalog.json
  question-banks/
    <unit-id>/
      <subtopic-id>.json
```

Each bank file belongs to exactly one unit and one subtopic. Follow `data/question-bank.schema.json`.

Example:

```json
{
  "unit_id": "unit-x",
  "chapter_id": "work-study",
  "subtopic_id": "work-study-introduction-definition-objectives-and-scope-of-work-study",
  "sets": [
    {
      "title": "Practice Set 1",
      "duration_minutes": 30,
      "questions": [
        {
          "id": "ws-intro-001",
          "question": "Question text",
          "options": ["Option A", "Option B", "Option C", "Option D"],
          "answer": 0,
          "explanation": "Why option A is correct."
        }
      ]
    }
  ],
  "pyq_sets": []
}
```

## Current implementation status

- Professional responsive dashboard and syllabus navigation.
- Search across chapter and subtopic names.
- Unit X catalog: 11 chapters and 158 independently selectable subtopics.
- Sequential Previous/Next subtopic navigation.
- Separate Practice and PYQ set sections, each supporting Test Mode and Practice Mode.
- Test Mode with question navigator, timer when configured, response clearing, review marks, and submit confirmation.
- Practice Mode with immediate answer validation and a solution/explanation panel below the question controls.
- Result summary with question-wise answer and explanation review.
- Incorrect-response review and detailed saved attempt history.
- Progress and attempt snapshots saved locally in the browser using `localStorage`, scoped by both unit ID and subtopic ID. Existing Unit X progress stored under the earlier key format is read and migrated when a new attempt is saved.
- Unit registry currently contains Unit X only.
- **Chapter 1 — Work Study:** all 24 subtopics have one independent original 30-question Practice Set 1, for **720 questions**. A chapter-wide quality revision improved topic relevance and plausibility of distractors, balanced answer positions, and corrected ambiguous stems and a mismatched key.
- **Chapter 2 — Production Planning and Control:** all 11 subtopics have one independent 30-question Practice Set 1, for **330 questions**.
- **Chapter 3 — Inventory Control:** all 20 subtopics have one independent 30-question Practice Set 1, for **600 questions**. Calculation-focused topics include formula-based questions and worked explanations.
- **Chapter 4 — Material Handling Systems:** all 13 syllabus subtopics have one independent 30-question Practice Set 1, for **390 questions**.
- **Chapter 5 — Operations Research:** all 11 syllabus subtopics have one independent 30-question Practice Set 1, for **330 questions**. Coverage includes LP formulation, graphical method, simplex, Big-M, two-phase, duality, sensitivity, integer programming and dynamic programming.
- **Chapter 6 — Transportation Model:** all 10 syllabus subtopics have independent banks with 3 distinct starter questions each, for **30 questions**.
- **Chapter 7 — Assignment Model:** all 7 syllabus subtopics have independent banks with 3 distinct starter questions each, for **21 questions**.
- Chapters 1–7 therefore contain **96 independent subtopic banks and 2,421 original practice questions**. Structural validation checked question counts, four unique options, answer-index ranges, explanations, source labels, bank ownership and empty PYQ collections. Answer positions are balanced across A–D within each set.
- Chapters 6 and 7 use intentionally short starter sets rather than padding each subtopic to 30; add more only when distinct coverage justifies it.
- All questions in Chapters 1–7 are original practice questions, not verified previous-year questions. Their `pyq_sets` collections remain separate and empty until genuine PYQs are verified and added.
- Chapters 4 and 5 are first-release practice banks. Structural validation has been completed; technical accuracy and distractor quality should continue to receive subject-expert review before treating these banks as fully calibrated exam material.
- Unit mock tests are not shown until a curated, working unit mock flow is available.

## GitHub Pages

Repository: https://github.com/Veera0901/TNPSC-CTS

Published site: https://veera0901.github.io/TNPSC-CTS/

The application uses relative paths to load registry, catalog and question-bank JSON files.
