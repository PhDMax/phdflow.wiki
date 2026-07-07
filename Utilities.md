# Tools

Four focused utilities for everyday research tasks. Each tool has a **History sidebar** on the left that saves previous sessions — click any entry to reload it. The search bar in the history sidebar accepts plain text or an AI query (requires Odysseus).

---

## PDF Tools

All PDF operations work fully offline. The original file is never modified — output is always saved as a new file.

### Merge
Combine multiple PDFs into a single file. Click **Select PDFs & Merge…**, choose your files in order, and save.

### Split
Divide a PDF into separate files by page ranges (e.g. `1-3, 4-7, 8-end`). Each range becomes its own PDF.

### Extract
Save specific pages to a single new PDF (e.g. `2, 5, 8-11`). Unlike Split, all extracted pages go into one output file.

### Remove Pages
Delete specific pages from a PDF (e.g. `3, 7, 12-15`). The result is saved as a new file.

### Rotate
Rotate all pages clockwise by 90°, 180°, or 270°. Useful for fixing scanned documents.

### Page Numbers
Stamp page numbers onto every page. Choose position, starting number, and font size.

### Page Manager
Visually reorder, rotate, or delete pages. Drag thumbnails into a new order, rotate individual pages 90° at a time, and remove pages — then save the result as a new PDF.

### Watermark
Overlay a text or image watermark across every page. Choose opacity, rotation angle, and position (e.g. centered, diagonal).

### Metadata
View and edit a PDF's document properties — title, author, subject, and keywords.

### Insert Blank Pages
Add blank pages at any position in the document, in any standard page size (A4, Letter, etc.).

### Crop
Trim margins from every page by entering top/bottom/left/right values.

### PDF ⇄ Images
Export pages to PNG or JPEG image files, or build a new PDF from a set of images.

### OCR — Make Searchable
Recognizes text on each page and adds an invisible, selectable text layer on top — the page images themselves are unchanged. Runs fully offline (English only for now). Useful for making scanned documents searchable and copy-pasteable. Larger documents take longer; keep PhDFlow open while it runs.

### Sign
Apply a real cryptographic signature (PAdES/PKCS#7) to a PDF using your own certificate — verifiable in any PDF reader, and legally meaningful if your certificate was issued by a trusted authority (e.g. your university or a national eID).

1. Select the **Source PDF** to sign.
2. Select **Your certificate** — a `.p12`/`.pfx` file containing your private key and certificate (e.g. exported from your university's eID or a CA-issued certificate). Only the file path is remembered between sessions; the password is never stored.
3. Enter the **certificate password** and click **Verify** to check it's valid and see the signer name, issuer, and expiry date.
4. Optionally fill in **Reason**, **Location**, and **Contact Info** — these are embedded in the signature metadata.
5. Optionally enable **"Also add a visible 'Digitally signed by…' stamp"** to place a small info box on the first or last page.
6. Click **Sign & Save…** and choose where to save the signed PDF.

PhDFlow does not generate or manage self-signed certificates — bring your own from a trusted issuer.

---

## Citations

Two tools in one view: a word counter and a citation formatter.

### Word Counter

Paste any text to get an instant breakdown:

| Stat | What it counts |
|------|---------------|
| Words | Total word count |
| Characters | Character count including spaces |
| Sentences | Approximate sentence count |
| Paragraphs | Paragraph count |
| Reading time | Estimated at 200 words/minute |
| Unique words | Vocabulary size |

Click **Copy stats** to copy all figures to the clipboard.

### Citation Formatter

Look up any paper by DOI and format the citation instantly:

1. Paste a DOI (e.g. `10.1038/s41586-023-06792-0`) into the input field
2. Click **Look up** — title and authors appear
3. Choose a citation style: **APA 7th**, **Vancouver**, **Harvard**, or **BibTeX**
4. Click **Copy ✓** to copy the formatted citation

The formatted citation updates immediately when you switch style.

---

## Unit Converter

Convert between common scientific units across multiple categories.

1. Select a **category** from the dropdown (Length, Mass, Temperature, Pressure, Volume, etc.)
2. Type a value in any field — all other units update instantly
3. Previous conversions are saved in the History sidebar

---

## Stats Assistant

A chat-based statistician ("Dr. Stats") that helps researchers choose the right test, plan sample sizes, and run power analyses. Three tabs: **Chat**, **Test Selector**, and **Power**.

### 💬 Chat tab

Talk to Dr. Stats as you would a consulting statistician. Describe your study design, and the assistant will ask clarifying questions to determine your outcome type, number of groups, whether measurements are paired, expected effect size, desired α and power — then recommend the appropriate test, calculate the required sample size, explain assumptions, and provide ready-to-run code.

Requires an Odysseus API key (Settings → AI/Odysseus). A static help message is shown when Odysseus is unavailable.

### 📊 Test Selector tab

A manual decision tree for users who prefer to browse. Answer a short sequence of questions and receive the matching test with a full code template.

### ⚡ Power tab

A G*Power-style calculator built into the app — no external software needed.

**Supported tests**

| Test | Solve for |
|------|-----------|
| Independent-samples t-test | N per group, Power, or Cohen's d |
| One-sample / paired t-test | N, Power, or Cohen's d |
| One-way ANOVA | N per group, Power, or Cohen's f |
| Pearson / Spearman correlation | N, Power, or r |
| Chi-squared (contingency / GoF) | N, Power, or Cohen's w |
| Multiple regression | N, Power, or Cohen's f² |

Set **α** (0.001–0.10), **Power** target (0.70–0.99), and the known parameters; the calculator solves for the missing value.

### Language support

Code outputs are available in **R** (base + tidyverse), **Python** (scipy / pingouin / statsmodels / sklearn), and **SPSS** syntax. Switch with the language toggle above the code panel.

### Supported analyses

| Category | Tests available |
|----------|----------------|
| Compare groups | One-sample t-test, Welch's t-test, Paired t-test, Mann-Whitney U, Kruskal-Wallis, One-way ANOVA, Two-way ANOVA, Repeated-measures ANOVA |
| Relationships | Pearson correlation, Spearman correlation, Linear regression, Logistic regression, Poisson regression, Multiple regression |
| Categorical | Chi-squared test of independence, Chi-squared goodness of fit, Fisher's exact test, Cohen's Kappa |
| Other | Shapiro-Wilk normality test, Cox proportional hazards (survival), PCA (dimensionality reduction), Linear mixed-effects model (lme4) |

---

← [[Whiteboard]] | Next: [[Discover]] →
