# Format Conversion

**Bidirectional Conversion Between PDF, DOCX, Markdown, HTML, JSON, CSV, YAML, XML, and EPUB**

---

## Overview

The Format Conversion module handles transformation between all major document and data formats. It preserves formatting, structure, and metadata wherever possible, with configurable output options for each format pair. This powers document repurposing workflows, data migration between systems, and content publishing across multiple channels.

---

## Conversion Matrix

```
FROM \ TO    | PDF | DOCX | MD  | HTML | JSON | CSV | YAML | XML | EPUB
-------------|-----|------|-----|------|------|-----|------|-----|-----
PDF          |  -  |  Y   |  Y  |  Y   |  Y*  |  Y* |  -   |  -  |  -
DOCX         |  Y  |  -   |  Y  |  Y   |  -   |  -  |  -   |  -  |  -
Markdown     |  Y  |  Y   |  -  |  Y   |  -   |  -  |  -   |  -  |  Y
HTML/URL     |  Y  |  -   |  Y  |  -   |  -   |  -  |  -   |  -  |  -
JSON         |  -  |  -   |  -  |  -   |  -   |  Y  |  Y   |  -  |  -
CSV          |  -  |  -   |  -  |  -   |  Y   |  -  |  -   |  -  |  -
YAML         |  -  |  -   |  -  |  -   |  Y   |  -  |  -   |  -  |  -
XML          |  -  |  -   |  -  |  -   |  Y   |  -  |  -   |  -  |  -
RSS/Atom     |  -  |  -   |  Y  |  -   |  Y   |  -  |  -   |  -  |  -
EPUB         |  -  |  -   |  Y  |  Y   |  -   |  -  |  -   |  -  |  -

Y = Supported    Y* = Structured extraction    - = Not applicable
```

---

## Document Conversions

### PDF to Markdown
- Extracts text with heading hierarchy detection (H1-H6 based on font size)
- Table conversion to Markdown pipe tables
- Image extraction with reference links
- Code block detection from monospace font regions
- List detection (ordered and unordered) from indentation patterns
- Link preservation from embedded hyperlinks

### DOCX to PDF
- Full style preservation (fonts, colors, spacing, alignment)
- Table rendering with borders and cell formatting
- Image embedding with aspect ratio maintenance
- Header/footer reproduction including page numbers
- Table of contents generation from heading structure

### HTML/URL to PDF
- Full JavaScript rendering via headless browser (Playwright/Puppeteer)
- Configurable page size (A4, Letter, Legal, custom dimensions)
- Print-optimized CSS media query activation
- Header/footer injection with page numbers
- Margin and scale configuration
- Mobile-optimized rendering for responsive designs

### URL to Markdown
- Clean content extraction stripping navigation, ads, and boilerplate
- into.md service integration for high-quality documentation conversion
- RSS/Atom feed conversion to structured Markdown articles
- Readability-based content extraction for blog posts and articles

---

## Data Format Conversions

### CSV to JSON
```
Input CSV:
  name,email,role
  Alice,alice@co.com,Engineer
  Bob,bob@co.com,Designer

Output JSON:
  [
    {"name": "Alice", "email": "alice@co.com", "role": "Engineer"},
    {"name": "Bob", "email": "bob@co.com", "role": "Designer"}
  ]

Options:
  - Custom delimiter detection (comma, semicolon, tab, pipe)
  - Header row mapping (first row, specified row, no header)
  - Type inference (string, number, boolean, date)
  - Nested object creation from dot-notation headers
  - Encoding detection (UTF-8, Latin-1, Shift-JIS)
```

### JSON to CSV
- Flattening nested objects with configurable delimiter (dot, underscore)
- Array handling (expand rows, join values, or separate columns)
- Column ordering (alphabetical, original, custom)
- Header customization and renaming

### JSON to YAML / YAML to JSON
- Bidirectional lossless conversion
- Comment preservation in YAML (where possible)
- Multi-document YAML handling
- Anchor and alias resolution

### XML to JSON
- Element-to-object mapping with configurable attribute handling
- Namespace awareness and prefix stripping
- Array detection for repeated sibling elements
- CDATA content extraction

### JSON Utilities
- Pretty-printing with configurable indentation (2/4 spaces, tabs)
- Minification for production deployment
- JSON repair for malformed files (trailing commas, unquoted keys)
- RFC 6902 JSON Patch application for structured modifications

---

## EPUB Processing

### EPUB to Text/Markdown
- Chapter structure extraction with table of contents
- Image extraction and reference linking
- Metadata extraction (title, author, publisher, ISBN, language)
- Full-text search indexing via local vector index
- Q&A interface for book content via RAG pipeline

### EPUB Management
- OPDS catalog browsing for ebook discovery
- Batch download from OPDS-compatible ebook libraries
- Reading progress tracking with bookmark management
- Ebook format detection and compatibility checking

---

## Conversion Pipeline Configuration

```
pipeline:
  input:
    source: "s3://documents/incoming/"
    formats: ["pdf", "docx", "html"]
  
  conversions:
    - from: pdf
      to: markdown
      options:
        preserve_tables: true
        extract_images: true
        heading_detection: font_size
    
    - from: docx
      to: pdf
      options:
        page_size: A4
        include_toc: true
    
    - from: html
      to: pdf
      options:
        render_js: true
        viewport: 1920x1080
        print_media: true
  
  output:
    destination: "s3://documents/converted/"
    naming: "{{original_name}}.{{output_format}}"
```

---

### Keywords
`format conversion` `PDF to Markdown` `DOCX to PDF` `HTML to PDF` `CSV to JSON` `JSON to CSV` `XML to JSON` `YAML conversion` `EPUB processing` `document conversion` `pandoc` `data transformation` `file format` `markup conversion` `content migration`
