# Syllabus Repository Automation Rules

These instructions apply to the entire repository rooted at `C:\Edio\syllabus\master-db`.

## Automatic PDF workflow

Whenever the user attaches, uploads, drops, or references one or more syllabus PDFs in this workspace, including when the message contains only filenames or no additional instructions, process all accessible PDFs using this workflow. Do not ask the user to repeat these instructions or upload each semester separately.

### Batch uploads

- For PDFs supplied through `incoming-pdfs/`, reconcile sources with [pdf-import-log.md](pdf-import-log.md) at the start and end of each batch. Use SHA-256 to identify the same file even if it has been renamed. Check the Markdown outputs and master index before marking a source Imported. Record new revisions and unresolved sources separately.

- Accept a batch of semester PDFs for one course in a single message (for example, eight PDFs for Semesters 1–8). Inventory every supplied PDF and identify the institution, course, and term from its contents before assigning output paths. Use filenames as clues and verify them against the document. Attachment order does not determine semester order.
- Process each source separately and group verified content by destination path. Keep separate courses separate, split PDFs that explicitly cover multiple terms, and preserve branch or elective variants within their applicable term. Use corroborating PDFs from the same batch to resolve shared metadata when the match is clear.
- If multiple sources target the same path, deduplicate identical material and combine complementary material. If sources disagree on the same subject or a proposed write conflicts with an existing syllabus, preserve the existing file and report the conflict unless the user has specified which version to use. Do not silently overwrite one source with another.
- Finish all unambiguous terms even if some PDFs are unreadable, unavailable, or ambiguous. After processing, verify one index row per successfully written path and report any pending PDFs or conflicts alongside the per-term subject counts.

### 1. Detect metadata and create the destination

Read the PDF itself and infer, from its cover, headers, and contents:

- `country` (default to `india` only when the PDF gives no contrary indication)
- `segment`: `universities`, `schools`, or `exams`
- `gov_type`: `central`, `state`, or `private`
- `state` (for example, `Chhattisgarh` or `National`)
- `inst_id`: lowercase filesystem-safe slug such as `smkv`, `csvtu`, `cbse`, or `ugc-net`
- `inst_name`: full institution, board, or exam name
- `course_id`: lowercase filesystem-safe slug such as `mba`, `mca`, `btech-civil`, `class-12`, or `bengali`
- `course_name`: full course, class, exam, or subject name
- `stream`: for example, `Management`, `Computer Science`, `Engineering`, `Science`, or `Arts`
- `term_id`: lowercase term slug such as `sem-1` or `sem-2`; use `syllabus` only if the source defines no semester, year, or other term

Create missing directories under:

`{country}/{segment}/{gov_type}/{inst_id}/{course_id}/`

Create `master-index.md` if it is missing. Ask one brief question only when `inst_id` or `course_id` cannot be determined from the PDF text. For other uncertain metadata, use the most conservative PDF-grounded value and mention the uncertainty in the completion report.

### 2. Extract strictly from the PDF

- Every subject code, title, unit, topic, subtopic, textbook, reference, and URL must come from the PDF. Do not supplement it with web searches, memory, or invented material.
- Extract all included syllabus content. Do not summarize, truncate, replace content with `etc.`, or silently skip entries.
- Preserve the original language and script verbatim. Never translate or transliterate source content.
- Exclude only marks/credit-distribution tables, internal/external weightage, exam duration, class-test rules, Course Objectives, and Course Outcomes.
- Although credit-distribution tables are excluded, retain an individual subject's credit value in its subject metadata when the PDF explicitly provides it.
- When extraction quality is uncertain because a page is scanned or malformed, use OCR or visual inspection and verify against the rendered page before writing output. Never guess illegible text.

### 3. Split terms and use the required Markdown schema

Write one file per semester or term at:

`{country}/{segment}/{gov_type}/{inst_id}/{course_id}/{term_id}.md`

If a PDF includes multiple semesters or terms, split it into separate files such as `sem-1.md`, `sem-2.md`, and so on.

Every syllabus file must use this app-parseable format:

```markdown
---
country: {country}
segment: {segment}
gov_type: {gov_type}
inst_id: {inst_id}
course_id: {course_id}
term: {term_id}
---

# [{subject_code}] {subject_name}
> Type: {THEORY | LAB | PROJECT | ACTIVITY | EXAM} | Credits: {credits} | Group: {specialization}

## {Unit / Module / Experiment Title}
- {Main Topic}
  - {Subtopic}
    - {Sub-subtopic}

### Textbooks
- {Book Title — Author (Edition, Publisher)}

### Reference Books
- {Book Title — Author (Edition, Publisher)}

### E-Resources
- {Resource Title: exact-url-from-pdf}

---
```

Schema rules:

- Write one main topic per Markdown bullet. Split topic sequences at explicit separators such as semicolons and numbered items, even when the PDF prints the entire unit as one paragraph. Check the meaning before splitting comma-separated phrases.
- Put dependent items under their parent topic with two spaces before the subtopic bullet and four spaces before the sub-subtopic bullet. Follow the source's grouping, including lists introduced by a label, colon, or parentheses. Keep peer topics at the same level and split nested lists only when the relationship is clear.
- Before saving, review every unit for paragraph-sized bullets that combine distinct syllabus topics. Preserve the source wording and original script while restructuring its lists.

- Omit `[{subject_code}]` when no code is present.
- Omit `Credits` or `Group` from the blockquote when absent. Omit the blockquote entirely when none of its fields are available.
- If there is no unit heading, convert numbered blocks (`1.`, `2.`, `3.`) into `## Unit 1`, `## Unit 2`, `## Unit 3`. For labs, use `## List of Experiments` when that accurately reflects the PDF.
- Omit `### Textbooks`, `### Reference Books`, and `### E-Resources` sections when absent from the PDF.
- Separate subjects with `---`.

### 4. Maintain the master index

Maintain `C:\Edio\syllabus\master-db\master-index.md` with exactly these columns:

```markdown
# Master Syllabus Index

| country | segment | gov_type | state | inst_id | inst_name | course_id | course_name | stream | term_id | term_label | syllabus_path |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
```

For every syllabus file created or updated, insert or update exactly one row. Treat `syllabus_path` as the unique key and never create duplicates. Store paths with forward slashes and relative to the repository root:

`{country}/{segment}/{gov_type}/{inst_id}/{course_id}/{term_id}.md`

Format `term_label` for people, for example `sem-1` as `Semester 1` and `syllabus` as `Full Syllabus`.

Before finishing, verify that every reported syllabus file exists, its front matter matches its path, all detected terms are represented, and the index has one and only one matching row per path.

### 5. Completion report

After processing a single PDF or batch, respond concisely with:

1. Every syllabus `.md` path created or updated.
2. The exact `master-index.md` row added or updated for each path.
3. The total number of subjects extracted for each semester or term.
4. Any PDFs or terms that could not be completed, with the specific reason.

