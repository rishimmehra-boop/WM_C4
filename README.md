# Wealth Management & Financial Planning Analytics: Learning Companions

AI-enabled learning companions for chapters of *Wealth Management and Financial Planning Analytics*. Each one holds the full chapter text, interactive tools, practice questions and an AI tutor grounded in that chapter.

## Chapters

| Chapter | Artifact source | Standalone page (GitHub Pages) |
| --- | --- | --- |
| 1 · Integrating Wealth Management & Financial Planning | `chapter-01/index.html` | `chapter-01/site/index.html` |
| 4 · Know Your Client Requirements (KYCR) | `index.html` | `site/index.html` |

The artifact source files have no `<html>`/`<head>` wrapper because the Claude artifact host adds one when publishing. The `site/` copies are complete pages that run on any web host.

## Chapter 1 contents

- Full chapter (sections 1.1–1.6), including Arjun's story and every case
- Four Pillars Check: Protect, Multiply, Optimize and Distribute, with a coverage wheel
- Seven Elements matching exercise
- Planning Filter: suitability, timing, risk alignment and integration
- Integration Loop, an exercise ordering Kunal's plan, and a calculator for Priya's rebalancing
- The chapter's 5 MCQs, AI-generated extra questions, the 7 thought-provoking questions, and the AI tutor

## Chapter 4 contents

- Full chapter (sections 4.1–4.4), with practice illustrations and the Kavya Reddy case study
- Report Card Lab: surplus estimate plus the five Financial Report Card ratios, graded, with a prioritised action plan
- DTI ready reckoner shown as a heatmap, with a loan check
- Objective Matrix (5×5), Time Priority Matrix (3×3) and Table 4.1
- Risk-tolerance score classifier
- The chapter's 15 MCQs, AI-generated extra questions, the thought-provoking questions, and the AI tutor

## AI features

The AI tutor runs only when a page is opened as a Claude artifact. On any other host, such as GitHub Pages, everything else works, and the tutor answers by searching the chapter text instead of calling the AI.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under *Source*, choose **Deploy from a branch**. Select the `main` branch and the `/ (root)` folder.
3. The companions are then live at:
   - Chapter 1: `https://<user>.github.io/<repo>/chapter-01/site/`
   - Chapter 4: `https://<user>.github.io/<repo>/site/`
