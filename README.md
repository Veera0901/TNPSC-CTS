# TNPSC-CTS

Mobile-friendly, topic-wise MCQ practice platform for TNPSC Combined Technical Services.

## Standard learning hierarchy

The entire platform uses one consistent structure for every unit:

**Unit → Chapters → Subtopics → MCQ Practice Sets**

- Every unit contains syllabus-aligned chapters.
- Every chapter is divided into individually selectable important subtopics.
- **Every subtopic has its own independent MCQ bank**; questions from two subtopics are never combined in subtopic practice.
- Each subtopic has its own default 30-question practice set, additional sets, separate PYQ collection and independent progress tracking.
- A practice set contains **30 questions by default**.
- 30 is not a question-bank limit. More sets can be added to any subtopic and the total question bank is unlimited.
- Keep PYQs separately identified from newly created practice questions.
- Topic/subtopic practice must not mix questions from unrelated subtopics.
- Mixed questions belong in chapter, unit or full-syllabus mock tests as appropriate.
- Reuse this same hierarchy when adding all future units; do not create a different structure for each unit.

## Current scope: Unit 10 – Industrial Engineering & Management

The hierarchical topic catalog is stored in `data/unit-x-topic-catalog.json`. It contains the current chapter/subtopic inventory and the reusable MCQ policies.

Preparation should follow the official TNPSC syllabus order. Work Study is the starting chapter; do not skip ahead based on which question sets happen to be available.

## Practice experience

Planned features include:
- Topic and subtopic selection
- 30-question default practice sets with no hard cap
- Separate PYQ practice
- Four-option MCQs
- Save and next, clear response, mark for review and question palette
- Explanations and answer review
- Topic-wise progress and accuracy
- Chapter, unit and full-syllabus mock tests

## GitHub Pages

Repository: https://github.com/Veera0901/TNPSC-CTS

If GitHub Pages is enabled for the `main` branch and repository root, the web app is served from the repository root. The topic catalog is loaded from the `data/` directory.

## Content quality

Questions must be checked against the official TNPSC syllabus and reliable source material. Label genuine previous-year questions with their exam year/code; label adapted or newly written questions accurately. Never present generated practice questions as verbatim PYQs.
