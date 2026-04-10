# PDF Engine

**Parse, Extract, Manipulate, Secure, and Batch-Process PDF Documents**

---

## Overview

The PDF Engine is the core document processing layer. It handles every PDF operation from basic text extraction to complex manipulations like merging, splitting, watermarking, encryption, metadata management, and batch processing. The engine supports both native (text-based) and scanned (image-based) PDFs through integrated OCR.

---

## Processing Pipeline

```
+------------------+     +------------------+     +------------------+
| 1. INGEST        | --> | 2. CLASSIFY      | --> | 3. EXTRACT       |
| - File upload    |     | - Native vs scan |     | - Text content   |
| - URL download   |     | - Page count     |     | - Tables         |
| - Email attach   |     | - Language detect |     | - Images         |
| - Batch import   |     | - Quality assess |     | - Metadata       |
+------------------+     +------------------+     +------------------+
                                                           |
+------------------+     +------------------+     +--------v---------+
| 6. DELIVER       | <-- | 5. SECURE        | <-- | 4. TRANSFORM     |
| - Storage save   |     | - Watermark      |     | - Merge/split    |
| - API response   |     | - Encrypt        |     | - Convert format |
| - Email send     |     | - Permissions    |     | - Reorder pages  |
| - Webhook notify |     | - Strip metadata |     | - Compress       |
+------------------+     +------------------+     +------------------+
```

---

## Text Extraction

### Extraction Engines

| Engine | Type | Strengths | Limitations |
|---|---|---|---|
| **PyMuPDF (fitz)** | Native PDF | Fast, accurate, preserves layout | No OCR for scanned docs |
| **pdfplumber** | Native PDF | Excellent table detection | Slower on large files |
| **PDFMiner** | Native PDF | Deep layout analysis | Complex API |
| **Tesseract OCR** | Scanned PDF | Open source, 100+ languages | Accuracy depends on quality |
| **PaddleOCR** | Scanned PDF | High accuracy, Asian languages | Requires Python + model |
| **WiseOCR** | Cloud OCR | High accuracy, fast | API key required |

### Extraction Strategy
```
PDF Input
    |
+---v-----------+
| Text present? |
+---+-----------+
    |         |
   YES        NO
    |         |
+---v---+ +---v---+
|Native | | OCR   |
|Parser | |Engine |
+---+---+ +---+---+
    |         |
    +----+----+
         |
    +----v----+
    | Unified |
    | Output  |
    +---------+
```

The engine auto-detects whether a PDF contains selectable text or is a scanned image, routing to the appropriate extraction method automatically.

---

## Table Extraction

| Method | How It Works | Best For |
|---|---|---|
| **pdfplumber** | Line detection + cell grouping | Simple, well-structured tables |
| **Tabula** | Java-based area detection | Complex multi-page tables |
| **Camelot** | Lattice and stream parsing | Tables with visible borders |
| **Custom parser** | Heuristic column alignment | Tables without borders |

### Output Formats for Tables
- Pandas DataFrame for in-memory analysis
- CSV export for spreadsheet compatibility
- JSON array of objects with header mapping
- HTML table for web display
- Markdown table for documentation

---

## PDF Manipulation

### Page Operations
| Operation | Description |
|---|---|
| **Merge** | Combine multiple PDFs into a single document |
| **Split** | Extract specific pages or page ranges into separate files |
| **Reorder** | Rearrange page sequence within a document |
| **Rotate** | Rotate pages by 90, 180, or 270 degrees |
| **Delete** | Remove specific pages from a document |
| **Insert** | Insert pages from one PDF into another at a specified position |
| **Compress** | Reduce file size by optimizing images and removing redundant data |

### Content Operations
| Operation | Description |
|---|---|
| **Watermark** | Add text or image watermark to all or specific pages |
| **Header/Footer** | Add page numbers, dates, or custom text |
| **Annotation** | Add highlights, underlines, sticky notes programmatically |
| **Bookmark** | Create or modify document outline/bookmarks |
| **Link** | Add or extract hyperlinks within the document |
| **Redaction** | Permanently remove sensitive content (text, images) |

---

## Security Operations

### Encryption
```
Security Levels:
  - 40-bit RC4    (legacy compatibility, weak)
  - 128-bit RC4   (moderate security)
  - 128-bit AES   (strong, recommended)
  - 256-bit AES   (maximum security, PDF 2.0)

Configurable permissions:
  [x] Print document
  [x] Copy text
  [ ] Modify content
  [ ] Add annotations
  [ ] Fill form fields
  [ ] Extract pages
  [ ] Assemble document
```

### Password Management
- Set owner password (controls permissions)
- Set user password (controls document opening)
- Remove password protection (requires current password)
- Batch password application across multiple files

### Metadata Management
- Read all metadata fields (author, title, subject, keywords, creator, dates)
- Write/update metadata fields
- Complete metadata removal for anonymous distribution
- XMP metadata support for extended properties

---

## Batch Processing

```
Batch Pipeline:
  Input:  Directory of PDFs / URL list / API payload
     |
  Queue:  Redis job queue with priority levels
     |
  Workers: Parallel processing (configurable concurrency)
     |
  Operations: Any combination of extract/transform/secure
     |
  Output: Processed files + structured results (JSON/CSV)
     |
  Notify: Webhook/email on batch completion
```

### Batch Capabilities
- Process hundreds of PDFs in parallel with configurable worker count
- Apply consistent operations across all files (watermark, encrypt, convert)
- Progress tracking with percentage completion and estimated time remaining
- Error handling with per-file failure isolation (one failure doesn't stop batch)
- Results manifest with per-file status, output paths, and extracted data

---

## Sub-Modules

| Module | Path | Description |
|---|---|---|
| OCR Extraction | [ocr-extraction/](ocr-extraction/) | Tesseract, PaddleOCR, WiseOCR, medical OCR |

---

### Keywords
`PDF processing` `PDF parsing` `PyMuPDF` `pdfplumber` `PDF merge` `PDF split` `PDF encryption` `PDF watermark` `text extraction` `table extraction` `Tabula` `PDF manipulation` `batch PDF processing` `PDF security` `metadata extraction`
