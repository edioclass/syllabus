# PDF Import Log

Last reconciled: 2026-12-04. This log tracks the `incoming-pdfs/` folder.

## Status rules

- **Queued** — source is in the incoming folder and awaits processing.
- **Imported** — the output files exist and each has a matching master index row.
- **Needs review** — OCR, source metadata or a conflict requires review before import.
- **Duplicate** — the same PDF content is already tracked under another path. Record the new source path and link to the existing outputs.

On each requested batch, match files by SHA-256. If an imported PDF has the same fingerprint and its outputs and index rows still exist, skip reimporting it. A changed fingerprint is a new revision, even if the filename is the same. Record it separately and compare versions before replacing any syllabus. Use one row per incoming source and revision. Keep old rows for history.

## UGC-NET batch

| Source PDF | Subject code | Status | Verified output | SHA-256 | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `incoming-pdfs/Defence and Strategic Studies_English.pdf` | 11 | Imported | [Defence and Strategic Studies](india/exams/central/ugc-net/defence-and-strategic-studies/syllabus.md) | `1f4abca8a373bcbdffd973bd04484ce3569b2a0ec4a5856f196b02529ace97b4` | Output and master index row verified. |
| `incoming-pdfs/Economics_English.pdf` | 01 | Imported | [Economics](india/exams/central/ugc-net/economics/syllabus.md) | `e6d6cb3a4169ed18ec420754888fbdc31396c963bde8d5f0b5c81920c829c6f9` | Output and master index row verified. |
| `incoming-pdfs/Education_English.pdf` | 09 | Imported | [Education](india/exams/central/ugc-net/education/syllabus.md) | `f6b6aa207b663cbf3fd4cc7bdfc799ff8517b82391cbdc00d540f639d43a4268` | Output and master index row verified. |
| `incoming-pdfs/HINDI.pdf` | 20 | Needs review | — | `c5bf583f3d0d2b14ffdd28594e83bb69e5f29bc69edf547d31c2d9e71327e939` | Scanned Devanagari. Verify transcription and unit boundaries against the PDF. |
| `incoming-pdfs/History_English.pdf` | 06 | Imported | [History](india/exams/central/ugc-net/history/syllabus.md) | `efad6ed8efe2ed6a2012dff98fbd5cd8a595e631baafb06494c21b8044617cbd` | Output and master index row verified. |
| `incoming-pdfs/Home Science_English.pdf` | 12 | Imported | [Home Science](india/exams/central/ugc-net/home-science/syllabus.md) | `3d8f5ec47e53a8d075e5df657ddfecd63ac8b1704e9c868b16cbd694671e871d` | Output and master index row verified. |
| `incoming-pdfs/Maithili_Maithili.pdf` | 18 | Needs review | — | `80ab95939219a3f3489ad220095d36652cca8e97efec8b0401ac1d1569ffa6cb` | Scanned Devanagari. Verify transcription and unit boundaries against the PDF. |
| `incoming-pdfs/Management_English.pdf` | 17 | Imported | [Management](india/exams/central/ugc-net/management/syllabus.md) | `c3bd281b2b754ab4a23ba409cd12709b7af3be3d43602db6cfa168951ebf7156` | Output and master index row verified. |
| `incoming-pdfs/Music_English.pdf` | 16 | Imported | [Music](india/exams/central/ugc-net/music/syllabus.md) | `7ebd09ca5e30733ee0f5257cbf77f83dfdee58b7340d46c98c07002e31cb9dbd` | Output and master index row verified. |
| `incoming-pdfs/Philosophy-English.pdf` | 03 | Imported | [Philosophy](india/exams/central/ugc-net/philosophy/syllabus.md) | `338c7a74843d3a888d506a458819f5942dad28f771441dea74e58ea600cd5356` | Output and master index row verified. |
| `incoming-pdfs/Political Science_English.pdf` | 02 | Imported | [Political Science](india/exams/central/ugc-net/political-science/syllabus.md) | `34dfb63fd2d7ee6fc920a54458e0f1c40263c8a9b66cc5bc6d8c84e80ab6e860` | Output and master index row verified. |
| `incoming-pdfs/Population Studies_English.pdf` | 15 | Imported | [Population Studies](india/exams/central/ugc-net/population-studies/syllabus.md) | `a897db9c017215f50920d7ba95347548cbd99281b89a257d7e2777a8cab8d50e` | Output and master index row verified. |
| `incoming-pdfs/Psychology_English.pdf` | 04 | Imported | [Psychology](india/exams/central/ugc-net/psychology/syllabus.md) | `6728da3ef176ca0c95cccd73f27ec2da18ef7338a08d66f9a8da254d28bb67b2` | Output and master index row verified. |
| `incoming-pdfs/Public Administration_English.pdf` | 14 | Imported | [Public Administration](india/exams/central/ugc-net/public-administration/syllabus.md) | `75f0ba9a01e7dc149543e9ef27ff762e6114382c9172dd953a75bfce88e7b315` | Output and master index row verified. |
| `incoming-pdfs/Social Work_English.pdf` | 10 | Imported | [Social Work](india/exams/central/ugc-net/social-work/syllabus.md) | `9027e93fd9dd30c02dbb8bedeeb23a2e8f02339df9cfb9e5db4aadfb36c073fc` | Output and master index row verified. |
| `incoming-pdfs/Sociology_English.pdf` | 05 | Imported | [Sociology](india/exams/central/ugc-net/sociology/syllabus.md) | `390db0d6ff7d8c46a43a650fce3f35bd229a307c729dcf2960e51a9d71f9e78b` | Output and master index row verified. |
