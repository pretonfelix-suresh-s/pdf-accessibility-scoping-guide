# PDF Types & Classification Guide — Accessibility Product Discovery Reference

A consolidated technical and product scoping taxonomy compiled during **0-to-1 PDF Accessibility capability development** to distinguish document structures, automation boundaries, and conformance risks across enterprise PDF workloads.

---

## Why This Matters for Product Scoping

Not all PDFs behave identically under automated accessibility checking. Separating **Tagged PDFs**, **AcroForms**, **Static/Dynamic XFA**, **Scanned/Image-only OCR layers**, and **ISO profiles (PDF/UA, PDF/A)** enables product teams to define accurate automated check coverage vs. manual SME validation rules cleanly.

---

## 1. Accessibility & Structure
- **Tagged PDF** — Contains a logical structure tree for accessibility and assistive technologies.
- **Untagged PDF** — Does not contain a PDF structure/tag tree.
- **Accessible PDF** — Designed to meet accessibility requirements; typically tagged and properly structured.
- **Inaccessible PDF** — Fails one or more accessibility requirements.
- **PDF with Logical Reading Order** — Content has a meaningful reading sequence.
- **PDF with Reflow** — Content can be presented in a different layout for easier reading.

## 2. Content & Behavior
- **Static PDF** — Content and layout are generally fixed.
- **Dynamic PDF** — Content or layout can change based on data, user input, calculations, or scripts.
- **Interactive PDF** — Contains interactive elements such as buttons, links, checkboxes, or form fields.
- **Non-interactive PDF** — Primarily intended for viewing or printing without interactive controls.

## 3. Forms
- **AcroForm PDF** — Uses standard PDF form fields.
- **XFA PDF** — Uses Adobe XML Forms Architecture.
- **Static XFA PDF** — XFA form with a fixed presentation.
- **Dynamic XFA PDF** — XFA form whose layout/content can dynamically change.
- **Fillable PDF** — Allows users to enter information into form fields.
- **Flattened PDF** — Form fields/annotations are converted to ordinary page content.

## 4. PDF Versions
- **PDF 1.0 – 1.7** — Legacy and core ISO 32000-1 generations.
- **PDF 2.0** — Modern ISO 32000-2 specification.

## 5. ISO & Specialized Standards
- **PDF/UA** — Universal Accessibility standard (ISO 14289).
- **PDF/A (1a, 1b, 2a/2b/2u, 3a/3b/3u, 4/4e/4f)** — Long-term archival and preservation profiles (level `a` includes logical structure).
- **PDF/X (1a, 3, 4, 4p, 5, 6)** — Printing and graphic-arts/prepress standards.
- **PDF/E** — Engineering document exchange.
- **PDF/VT** — Variable-data and transactional printing.
- **PDF/H** — Healthcare-related PDF specification work.
- **PDF/R** — Raster-oriented PDF specification.

## 6. Content Composition
- **Text PDF** — Contains selectable/searchable text.
- **Image-only PDF** — Pages consist primarily of scanned/raster images.
- **Scanned PDF** — Created by scanning physical documents.
- **OCR PDF** — Scanned/image PDF with an OCR text layer.
- **Hybrid PDF** — Contains both native text/vector content and raster images.
- **Vector / Raster / Text + Image / Multimedia PDF** — Graphics, raster, mixed, or audio/video embedded payloads.

## 7. Security & Access Control
- **Password-protected / Encrypted PDF** — Restricts access or parsing operations (critical edge case for automated scanners).
- **Digitally Signed / Certificate-based / Rights-managed PDF** — Cryptographic or DRM access controls.
- **Read-only / Restricted / Redacted PDF** — Operation locks or permanent sensitive content removal.

## 8. Annotations, Interactivity & Source
- **Interactive controls:** Annotated, Commented, Hyperlinks, Bookmarks/Outlines, JavaScript, Buttons, Embedded Files, PDF Portfolio.
- **Creation origin:** Born-digital, Scanned, Print-to-PDF, Exported (Word/Excel/InDesign), Generated programmatically, Converted.
- **Enterprise Use Cases:** E-books, Interactive Brochures, Invoices, Financial Statements, Government/Legal Forms, Technical Manuals, Research Papers, Presentations, Archival Records.
