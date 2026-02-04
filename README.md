# Exam Paper Annotator

Standalone HTML viewer to check how exam processing worked: view PDF pages with question/answer bounding boxes overlaid from annotation JSON.

## What it does

- **Select folder**: Pick a folder that contains PDFs and annotation JSON files (`*_qa_matching.json` or any `*qa_matching*.json`). Then choose a PDF and a JSON from the dropdowns and click **Load & show**.
- **Or choose files**: Use **Choose PDF** and **Choose JSON** to pick a single PDF and a single annotation file.

The viewer renders the PDF and draws bounding boxes from the JSON (questions in green, answers by pen color: blue/red/black). The sidebar lists all questions and answers from the annotation.

## Annotation JSON format

Same format as Paper Exam Grader / processing outputs:

- Top-level can have `qa_matching` with a `pages` array.
- Each page: `{ "page_number": 1, "questions": [...], "answers": [...] }`.
- Each question/answer can have `boundaries`: `{ "x", "y", "width", "height" }` in pixels or normalized 0–1.
- Answers may have `pen_color` ("blue", "red", "black").

Example: `chunk_1_pages_1-5_qa_matching.json` from the PaperExamGraderNanoBanana `outputs/` folder.

## How to run

1. **Open in a browser**  
   Double-click `index.html` or open it from your browser (Chrome/Edge recommended for folder picker).

2. **Use a folder**  
   - Click **Select folder** and choose the folder that contains your PDFs and `*_qa_matching.json` files.  
   - Pick a PDF and an annotation JSON from the dropdowns, then **Load & show**.

3. **Use single files**  
   - Click **Choose PDF** and select a PDF.  
   - Click **Choose JSON** and select the matching annotation JSON.  
   The viewer will load and show the first page with overlays; use **Previous** / **Next** to move between pages.

## Folder layout example

```
YourFolder/
  exam_part1.pdf
  chunk_1_pages_1-5_qa_matching.json
  exam_part2.pdf
  chunk_2_pages_6-9_qa_matching.json
```

No server required. For **Select folder** to work, use a modern browser (e.g. Chrome); if it’s not supported, use the file inputs instead.

## Vue reference (Paper Exam Grader)

On the live app (e.g. https://papergrade.pro/assessment/...):

- **AssessmentView.vue** – assessment page; shows chunk selector and either student or question view.
- **StudentView.vue** – shows exam papers and annotations: page images plus bounding boxes from `chunkData.qa_matching.pages` (questions in green, answers by `pen_color`). Same overlay logic is used in this standalone viewer.
