# IT Theoretical Question Bank — Google Sites handoff

## What is included

- `index.html`: a responsive visual prototype with navigation, question cards, search, filters, and bilingual answer layout. It is a design reference and local preview; Google Sites does not import a complete HTML site as editable pages.
- `PAGE-CONTENT.md`: page-by-page copy and reusable question template for rebuilding the site in Google Sites.
- `question-bank-template.csv`: a structured worksheet for preparing verified question entries before pasting them into Sites.

## Source status

The referenced ChatGPT conversation lists three Cloud Computing PDFs, but those attachments are not present in this project's `sources/` directory. That conversation recorded that the files were image-based and text extraction was not reliable. The local `sources/` folder contains a different set of PDFs; no lecture questions have been transcribed from them for this package. All bracketed content is a placeholder and must be replaced with verified text and page citations before publication.

## Recommended Google Sites page tree

1. Home
2. Lecture Questions
   - Lecture 1: Cloud Computing Overview
   - Lecture 2: Cloud Computing Mainstream Technologies
   - Lecture 3: Storage Resource Management in Server Virtualization Scenarios
3. Comparisons
4. Definitions
5. Advanced Questions
6. Practice & Revision

The three lecture names above come from the referenced conversation and should be checked against the final source files. Keep the page titles generic if the course source set changes.

## Rebuild and publish

1. Open [Google Sites](https://sites.google.com/) while signed in to your own Google account and choose **Blank site**.
2. Set the site name to **IT Theoretical Question Bank**. Use the subtitle **Information Systems & Technology | Study · Review · Practice**.
3. Add the pages from the recommended page tree using the **Pages** panel. Put each lecture as a subpage under **Lecture Questions**.
4. Use the **Themes** panel to choose a clean theme. Suggested palette: deep green `#176B5B`, dark ink `#162B3A`, warm off-white `#F4F7F5`, and pale mint `#E4F2ED`.
5. Build the Home page with a title banner, short English description, one Egyptian Arabic orientation sentence, and five linked cards/buttons for the main sections.
6. Create each question from the reusable layout in `PAGE-CONTENT.md`. Use a two-column layout when practical: English question and model answer first, Egyptian Arabic explanation second. Add a source line at the bottom.
7. Add a Google Sheets table or linked sheet for the question bank if you want easier maintenance. The CSV is a preparation template; import it into Sheets, then embed the sheet through **Insert → Sheets**. Do not expect CSV import to create Google Sites pages automatically.
8. Add a practice page with self-test prompts. For interactive quizzes, create a Google Form and insert it into the page.
9. Preview desktop and mobile layouts. Check links, Arabic direction/readability, source page numbers, and remove all `[bracketed placeholders]`.
10. Click **Publish** in Google Sites, choose the web address and visibility, review the publishing options, and publish from your account.

## Search and filters

The prototype's search and dropdown filters work in `index.html`. Google Sites does not offer a native site-wide filter for arbitrary question cards. Practical options:

- **Low maintenance:** organize questions by page and use browser find (`Ctrl+F` / `Cmd+F`).
- **Spreadsheet index:** embed a Google Sheet with filter views for lecture, type, and difficulty.
- **Custom interactive search:** host the HTML separately and embed its URL in Google Sites. This requires a separate hosting service and access settings; it is not a direct Google Sites import.

## Before adding a question

Confirm the wording, model answer, and lecture/page reference against the source. If a PDF is scanned, run OCR and verify the recognized text against the page image. Mark any useful material from outside the lectures as **External Reference** rather than presenting it as course content.
