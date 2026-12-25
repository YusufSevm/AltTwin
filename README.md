# AltTwin

Chart accessibility auditing for fairer educational assessments.

Developed by Yusuf Sevim for SLAY HACKS.

[Live demo](https://alttwin.yusuf230807.chatgpt.site)

## Problem
A chart description may sound informative while omitting values needed to answer an exam question. Students relying on that description may face multiple mathematically valid answers.

## Solution
AltTwin translates supported English descriptions into constraints, searches for matching alternative charts, compares answers, and suggests minimal additions when ambiguity is detected.

## Run locally
Download `index.html` and open it in a modern browser. No build step is required. For speech playback, browser speech support is required.

## How to use
1. Load an example or enter chart data.
2. Enter the chart description and select or type a supported exam question.
3. Run the audit and inspect the matching charts and answer groups.
4. Apply a suggested correction and retest when available.
5. Review the student view or export the report.

## Technology
HTML, CSS, JavaScript, rule-based constraint solving, local nearest-neighbor question-template suggestions, and browser speech synthesis.

## Scope and limitations
- One series of 3–6 nonnegative integers with an explicit upper bound.
- Supported English clauses and question templates only. Unsupported questions do not receive a verdict.
- Search limits: 60,000 matching charts or 500,000 search nodes.
- Image import requires manual verification of extracted values.
- Numerical sufficiency does not certify overall accessibility; educator review is required.

## Acknowledgments
The application includes an example adapted from the W3C WAI Long Description Example, site 3. The abbreviated description and question are original to AltTwin.
