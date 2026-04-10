# Document Generation

**Invoices, Contracts, Certificates, Reports, Legal Documents, and Technical Drawings**

---

## Overview

The Document Generation module creates professional documents from structured data and templates. It supports a wide range of document types across business, legal, financial, educational, and technical domains -- generating output in PDF, DOCX, XLSX, SVG, and DXF formats.

---

## Supported Document Types

### Business Documents

| Type | Output | Template Engine | Features |
|---|---|---|---|
| **Invoices** | PDF | JSON-to-PDF builder | Line items, tax calc, payment terms, branding |
| **Proposals** | PDF/DOCX | Markdown templates | Scope, pricing, timeline, terms |
| **Expense Reports** | PDF | Category aggregation | Receipt attachments, approval workflow |
| **Financial Overview** | PDF | Dashboard layout | Balance, transactions, invoices, charts |
| **Attendance Sheets** | XLSX | Excel template | Employee names, dates, hours, totals |
| **Daily Reports** | PDF/Markdown | Metric templates | Progress, blockers, metrics, memory tracking |

### Legal Documents

| Type | Output | Jurisdiction | Features |
|---|---|---|---|
| **Freelance Contracts** | PDF/DOCX | Multi-jurisdiction | SOW, payment terms, IP, termination |
| **NDAs** | PDF/DOCX | Multi-jurisdiction | Mutual/unilateral, term, scope |
| **Service Agreements** | PDF/DOCX | Multi-jurisdiction | Deliverables, milestones, warranties |
| **French Legal Docs** | PDF | France | Contrats, documents juridiques |
| **Rental Contracts** | Google Forms | Brazil | Lease registration via Google Forms |
| **Real Estate Appraisals** | PDF/DOCX | USA | Tracked changes, version history |
| **Deposition Reports** | PDF | USA | Structured prep from transcripts |

### Educational & Creative

| Type | Output | Features |
|---|---|---|
| **Certificates** | PDF/PNG | Diplomas, awards, course completions, custom designs |
| **Book Covers** | PNG/PDF | AI-powered design, typography, layout |
| **Meeting Notes** | Markdown/PDF | Structured minutes, decisions, action items |
| **Content Calendars** | XLSX/PDF | Weekly/monthly social media planning |
| **Academic Papers** | LaTeX/PDF | Citation management, journal formatting |

### Technical Documents

| Type | Output | Features |
|---|---|---|
| **DXF Drawings** | DXF/SVG | 2D technical drawings for manufacturing RFQ |
| **Architecture Diagrams** | SVG/PNG | Mermaid-based system architecture visualization |
| **Sun Path Diagrams** | SVG | Solar position, shadow analysis, thermal modeling |
| **QR Codes** | PNG/SVG | URL, text, vCard encoding for mobile scanning |

---

## Generation Pipeline

```
+------------------+     +------------------+     +------------------+
| 1. DATA INPUT    | --> | 2. TEMPLATE      | --> | 3. RENDER        |
| - JSON payload   |     | - Select template|     | - Populate data  |
| - CSV records    |     | - Customize style|     | - Apply branding |
| - Database query |     | - Set variables  |     | - Calculate totals|
| - API response   |     | - Define sections|     | - Format dates   |
+------------------+     +------------------+     +------------------+
                                                           |
+------------------+     +------------------+     +--------v---------+
| 6. DELIVER       | <-- | 5. BATCH         | <-- | 4. FINALIZE      |
| - Email          |     | - Process bulk   |     | - Add watermark  |
| - Cloud storage  |     | - Merge output   |     | - Set permissions|
| - API response   |     | - ZIP archive    |     | - Sign document  |
| - Print queue    |     | - Progress track |     | - Validate       |
+------------------+     +------------------+     +------------------+
```

---

## Template System

### Template Engines
- **Jinja2** -- Text-based templates for Markdown, HTML, LaTeX
- **python-docx** -- Word document template filling with style preservation
- **ReportLab** -- Programmatic PDF generation with pixel-perfect control
- **openpyxl** -- Excel spreadsheet generation with formulas and formatting
- **each::sense AI** -- AI-powered certificate and book cover design
- **LaTeX** -- Professional typesetting for academic and technical documents

### Template Variables
```
Common variables available in all templates:

  {{company.name}}          Company name
  {{company.logo}}          Company logo path
  {{company.address}}       Full address block
  {{client.name}}           Client/recipient name
  {{client.email}}          Client email
  {{date.today}}            Current date (formatted)
  {{date.due}}              Payment/delivery due date
  {{document.number}}       Auto-incremented document number
  {{items}}                 Line items array (for invoices)
  {{total}}                 Calculated total amount
  {{currency}}              Currency symbol/code
```

---

## Diagram Generation

### Mermaid Diagrams
- Flowcharts, sequence diagrams, class diagrams, state diagrams
- Entity-relationship diagrams for database documentation
- Gantt charts for project timeline visualization
- Rendered as SVG for web embedding or PNG for documents
- ASCII art fallback for terminal/email compatibility

### Architecture Diagrams
```
Input:  Structured definition (YAML/JSON)
     |
Process: Mermaid syntax generation
     |
Render: SVG via Mermaid CLI or API
     |
Output: SVG file, PNG image, or embedded in PDF/Markdown
```

---

## Batch Document Generation

| Use Case | Input | Output | Volume |
|---|---|---|---|
| **Monthly invoices** | Client database + billing records | Individual PDFs per client | 100-1000/month |
| **Course certificates** | Student list + course details | Personalized certificate per student | 50-500/batch |
| **Contract renewals** | CRM data + template | Pre-filled contracts for review | 20-100/quarter |
| **Financial reports** | Accounting data + period | Formatted P&L, balance sheet | 12/year |
| **Attendance records** | HR system + timesheet data | Monthly XLSX per department | 10-50/month |

---

### Keywords
`document generation` `invoice generator` `contract generator` `PDF creation` `certificate generation` `LaTeX` `python-docx` `ReportLab` `Mermaid diagrams` `template engine` `batch documents` `legal documents` `expense reports` `QR code generator` `DXF drawings`
