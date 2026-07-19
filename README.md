# Obesity Medicine Counseling Practice

A free, static, case-based counseling simulator for medical students.

**Repository name:** `obesity-medicine-counseling-practice`

## What this project does

This project lets learners practice written responses to six fictional obesity medicine counseling cases:

### Nutrition
1. Finding a Sustainable Eating Pattern
2. Nutrition During GLP-1 Therapy
3. Nutrition After Bariatric Surgery

### Exercise
4. Beginning Exercise With Knee Osteoarthritis
5. Exercise Expectations and Weight Maintenance
6. Preserving Strength During Weight Loss

For each case, the learner:

1. Reviews learning objectives.
2. Reads a brief pre-visit chart.
3. Responds to three patient statements.
4. Receives keyword-aware formative feedback.
5. Compares their counseling with a model response.
6. Reviews clinical pearls.

## Brutally honest limitations

This is **not an AI patient**.

It uses predetermined patient statements, static branching, and simple keyword matching. It cannot reliably judge:

- empathy or tone,
- clinical nuance,
- whether wording was respectful in context,
- the quality of motivational interviewing,
- medical reasoning that uses unexpected language,
- or whether a learner’s answer would work in a real clinical encounter.

A sophisticated response may occasionally be marked as missing an element simply because it used different wording. The feedback should therefore be treated as a learning prompt, not a grade.

Despite those limitations, this is still useful as a low-cost educational MVP because it gives students:

- realistic counseling prompts,
- repeated retrieval practice,
- exposure to evidence-based counseling principles,
- examples of strong clinical language,
- and a safe opportunity to rehearse before working with patients.

## Technology

The entire project uses only:

- `index.html`
- `README.md`
- HTML
- CSS
- vanilla JavaScript

There is:

- no API key,
- no backend,
- no database,
- no login,
- no student data storage,
- and no installation step.

## Run locally

Download or clone the repository and open `index.html` in a browser.

```bash
git clone https://github.com/YOUR-USERNAME/obesity-medicine-counseling-practice.git
cd obesity-medicine-counseling-practice
open index.html
```

On Windows, double-click `index.html` or run:

```bash
start index.html
```

## Publish with GitHub Pages

1. Create a new public GitHub repository named:

   `obesity-medicine-counseling-practice`

2. Upload:
   - `index.html`
   - `README.md`

3. Open the repository’s **Settings**.

4. Select **Pages**.

5. Under **Build and deployment**, choose:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/(root)**

6. Save.

GitHub will provide a public URL similar to:

```text
https://YOUR-USERNAME.github.io/obesity-medicine-counseling-practice/
```

## Customize the content

All cases are stored inside the `cases` JavaScript array near the bottom of `index.html`.

Each case contains:

```javascript
{
  id: "case-id",
  category: "Nutrition",
  title: "Case title",
  patient: {},
  objectives: [],
  steps: [],
  model: "Model counseling response",
  pearls: []
}
```

Each conversation step has:

```javascript
{
  patient: "Patient statement",
  hint: "Thinking prompt",
  keywords: [
    {
      label: "Counseling behavior",
      terms: ["possible", "matching", "phrases"]
    }
  ],
  next: "Next patient statement"
}
```

To make feedback more flexible, add several possible phrases to each `terms` array.

## Educational design

The simulator emphasizes:

- asking permission,
- person-first and non-stigmatizing language,
- exploring barriers and patient priorities,
- nutrition quality and sustainability,
- appropriate attention to protein and hydration during GLP-1 therapy,
- lifelong nutrition monitoring after bariatric surgery,
- FITT-VP-style exercise prescription,
- benefits of physical activity independent of weight loss,
- resistance training and preservation of function,
- shared decision-making,
- and one achievable next step.

## Privacy

The project runs entirely in the learner’s browser.

It does not send responses to a server or save them permanently.

Students should still be instructed not to enter:

- real patient names,
- medical record numbers,
- dates of birth,
- addresses,
- or any other identifiable health information.

## Educational disclaimer

This project is intended solely for medical education.

It does not:

- provide medical care,
- diagnose disease,
- prescribe treatment,
- replace clinical supervision,
- or replace faculty assessment.

## Suggested future improvements

Potential version 2 improvements:

- more counseling branches,
- a self-reflection screen,
- downloadable completion certificates,
- faculty-authored scoring anchors,
- additional pediatric and bariatric cases,
- accessibility testing,
- multilingual cases,
- and optional AI integration through a secure backend.

Do not place an OpenAI API key directly inside `index.html`. A public GitHub Pages site exposes all frontend code and would reveal the key.

## Author

Created as an open educational prototype for obesity medicine teaching.
