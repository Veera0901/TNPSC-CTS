# TNPSC-CTS

Mobile-first, Testbook-style practice platform for TNPSC Combined Technical Services (Mechanical Engineering).

## Reusable learning and test hierarchy

**Exam → Paper → Unit → Chapter → Subtopic → Practice Set**

This hierarchy is data-driven. The app reads the unit registry from `data/units.json`, loads each unit's syllabus catalog, and resolves question banks by unit and subtopic ID. Adding another unit should require adding its catalog and one registry entry; the same screens and test flow are reused.

## Independent question-bank rules

- Every subtopic is independently selectable and owns a separate question bank.
- Subtopic practice never mixes questions from other subtopics.
- Each practice set contains **30 questions by default**. This is a default set size, not a cap; add as many sets and questions as needed.
- Genuine/verified PYQs are stored in a separate `pyq_sets` collection, distinct from newly written practice questions.
- Chapter, unit and full-syllabus mock tests are separate modes and may mix questions only when explicitly curated for those tests.
- Progress and attempt history are keyed by subtopic ID and stored locally in the browser.

## Testbook-style user flow

1. Select a unit from the unit dashboard.
2. Open a chapter and select an individual subtopic.
3. Choose a practice set or a separate PYQ set.
4. Attempt questions with four options, question palette, previous/next, clear response and mark-for-review.
5. Submit and review score, accuracy, correct answers and explanations.
6. Return to the same subtopic to continue practice and track attempts.

The interface is responsive for mobile and desktop. A timer is shown when a set defines `duration_minutes`.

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

Each question bank file belongs to exactly one subtopic. Follow `data/question-bank.schema.json`. Example path:

`data/question-banks/unit-x/work-study-introduction-definition-objectives-and-scope-of-work-study.json`

Question bank file structure:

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

Use four options and a zero-based correct-answer index (0–3). Add a question's source/year when known. Do not label generated or adapted questions as PYQs. Only publish questions after checking the answer and explanation.

## Current status

- Unit X catalog: available, with independently listed subtopics.
- Generic dashboard and Testbook-style test flow: implemented.
- Unit registry: currently includes Unit X; future units can be added without changing the UI.
- Question banks: empty until verified MCQs are added. Empty banks are deliberately shown as "being prepared"; no fabricated questions are served.
- Some higher-level mixed mock/review features are staged for later expansion.

## GitHub Pages

Repository: https://github.com/Veera0901/TNPSC-CTS

Enable GitHub Pages from the `main` branch and repository root. The app uses relative paths and fetches the catalog and question banks from the repository.
