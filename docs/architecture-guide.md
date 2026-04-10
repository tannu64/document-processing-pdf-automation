# Architecture Guide

**System Design, Processing Pipeline, Storage Strategy, and Deployment Patterns**

---

## System Architecture

```
+=====================================================================+
||                        API LAYER                                  ||
||  [REST API] [CLI] [Webhook Receiver] [File Watcher] [Queue]      ||
+=====================================================================+
         |
+=====================================================================+
||                     ROUTING LAYER                                  ||
||                                                                   ||
||  +-------------------+  +-------------------+                     ||
||  | Document Router   |  | Format Detector   |                    ||
||  | - Classify type   |  | - MIME detection  |                    ||
||  | - Select pipeline |  | - Magic bytes     |                    ||
||  | - Priority assign |  | - Extension map   |                    ||
||  +-------------------+  +-------------------+                     ||
+=====================================================================+
         |
+=====================================================================+
||                     PROCESSING LAYER                               ||
||                                                                   ||
||  +-------------+  +-------------+  +-------------+  +-----------+ ||
||  | PDF Engine  |  | OCR Engine  |  | Converter   |  | Generator | ||
||  | - Extract   |  | - Tesseract |  | - PDF<>MD   |  | - Invoice | ||
||  | - Manipulate|  | - PaddleOCR |  | - JSON<>CSV |  | - Contract| ||
||  | - Secure    |  | - WiseOCR   |  | - XML<>JSON |  | - Certif. | ||
||  +-------------+  +-------------+  +-------------+  +-----------+ ||
+=====================================================================+
         |
+=====================================================================+
||                     KNOWLEDGE LAYER                                ||
||                                                                   ||
||  +-------------+  +-------------+  +-------------+  +-----------+ ||
||  | Vector DB   |  | SQLite FTS5 |  | Knowledge   |  | Note      | ||
||  | Embeddings  |  | Full-text   |  | Graph       |  | Systems   | ||
||  +-------------+  +-------------+  +-------------+  +-----------+ ||
+=====================================================================+
         |
+=====================================================================+
||                     STORAGE LAYER                                   ||
||                                                                   ||
||  +----------+  +----------+  +----------+  +----------+          ||
||  |PostgreSQL|  |  Redis   |  | S3/MinIO |  |  Local   |          ||
||  | Metadata |  |  Queue   |  | Files    |  | FS/SQLite|          ||
||  +----------+  +----------+  +----------+  +----------+          ||
+=====================================================================+
```

---

## Processing Pipeline Design

### Document Ingestion Flow

```
Input --> Format Detection --> Validation --> Route to Engine
                                                |
                            +-------------------+-------------------+
                            |                   |                   |
                        PDF Engine          OCR Engine         Converter
                            |                   |                   |
                            +-------------------+-------------------+
                                                |
                                         Post-Processing
                                         - Metadata tag
                                         - Index for search
                                         - Store results
                                         - Trigger delivery
```

### Engine Selection Logic

| Input | Condition | Engine | Reason |
|---|---|---|---|
| PDF | Has selectable text | PyMuPDF/pdfplumber | Native extraction is faster and more accurate |
| PDF | Scanned (image-only) | Tesseract/PaddleOCR | OCR required for image-to-text |
| PDF | Medical document | WiseDiag MedOCR | Specialized for healthcare layouts |
| DOCX | Standard document | python-docx | Direct XML parsing |
| Image | Photo of text | Tesseract | General-purpose image OCR |
| CSV/JSON | Data format | Custom parser | Schema-aware conversion |
| URL | Web page | Playwright + parser | JS rendering then extraction |

---

## Storage Strategy

### Hot Storage (Active Processing)
- **Redis** -- Job queues, processing status, rate limiters, caches
- **Local filesystem** -- Temporary files during processing

### Warm Storage (Recent Results)
- **PostgreSQL** -- Metadata, processing results, user configurations
- **SQLite** -- Per-project knowledge bases, FTS5 search indexes
- **Vector DB** -- Embeddings for semantic search

### Cold Storage (Archives)
- **S3/MinIO** -- Processed documents, generated files, backups
- **IPFS (Pinata)** -- Permanent decentralized document storage
- **Auto-Drive** -- Autonomys Network permanent storage

### Retention Policies

| Data Type | Hot | Warm | Cold | Delete |
|---|---|---|---|---|
| Processing queue | 24 hours | - | - | Auto |
| Results metadata | - | 90 days | Indefinite | Manual |
| Generated documents | - | 30 days | Indefinite | Policy |
| Original uploads | 7 days | - | Indefinite | Policy |
| Vector embeddings | - | Indefinite | - | On source delete |
| Temporary files | 1 hour | - | - | Auto cleanup |

---

## Scaling Considerations

### Horizontal Scaling Points
| Component | Scaling Method | Bottleneck |
|---|---|---|
| **PDF extraction** | Worker pool, 1 worker per CPU core | CPU-bound text extraction |
| **OCR processing** | GPU workers for PaddleOCR, CPU for Tesseract | GPU memory, model loading |
| **Document generation** | Stateless workers, scale on queue depth | Template rendering speed |
| **Vector search** | Index sharding, approximate nearest neighbor | Memory for index |
| **Format conversion** | Worker pool, parallelizable | I/O for large files |

### Queue-Based Architecture
```
Redis Queue Configuration:
  
  queues:
    critical:     # Invoice generation, urgent document processing
      concurrency: 4
      timeout: 60s
    
    standard:     # Regular document processing, OCR
      concurrency: 8
      timeout: 300s
    
    batch:        # Bulk operations, mass conversion
      concurrency: 2
      timeout: 600s
    
    knowledge:    # Embedding generation, index updates
      concurrency: 4
      timeout: 120s
```

---

## Security Model

| Layer | Protection |
|---|---|
| **API access** | API key or JWT authentication |
| **File upload** | Size limits, type validation, virus scanning |
| **Document storage** | AES-256 encryption at rest |
| **Transport** | TLS 1.3 for all external communication |
| **PII handling** | Auto-detection, configurable redaction |
| **Audit trail** | Full logging of document access and processing |
| **Secrets** | Vault/Bitwarden for API keys and credentials |

---

## Deployment

### Docker Compose
```
Services:
  api            - FastAPI application server
  pdf-worker     - PDF processing workers (4 instances)
  ocr-worker     - OCR processing workers (2 instances, GPU optional)
  gen-worker     - Document generation workers (2 instances)
  postgres       - Metadata database
  redis          - Queue and cache
  minio          - Object storage (S3-compatible)
```

### Kubernetes
```
Deployments:
  api-server          (2 replicas, HPA on CPU)
  pdf-worker          (4-16 replicas, HPA on queue)
  ocr-worker          (2-8 replicas, GPU node pool)
  gen-worker          (2-8 replicas, HPA on queue)
  knowledge-worker    (2-4 replicas)

StatefulSets:
  postgres            (1 primary + 1 replica)
  redis               (3 node cluster)

PersistentVolumes:
  minio-storage       (1TB, expandable)
  vector-index        (100GB SSD)
```

---

### Keywords
`document architecture` `processing pipeline` `microservices` `Docker` `Kubernetes` `Redis queue` `PostgreSQL` `S3 storage` `vector database` `horizontal scaling` `document security` `OCR pipeline` `batch processing` `deployment patterns`
