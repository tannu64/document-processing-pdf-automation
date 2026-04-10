# Knowledge Management & Agent Memory

**Persistent Memory Systems, Knowledge Graphs, Vector Search, RAG Pipelines, and Cross-Session Continuity**

---

## Overview

The Knowledge Management module provides the intelligence layer that makes document processing systems smarter over time. It combines persistent memory storage, semantic search via vector embeddings, knowledge graph construction, and retrieval-augmented generation (RAG) to create systems that learn, remember, and surface the right information at the right time.

This is the bridge between raw document data and actionable intelligence.

---

## Memory Architecture

```
+=====================================================================+
||                     MEMORY TYPES                                  ||
||                                                                   ||
||  +------------------+  +------------------+  +------------------+ ||
||  | Working Memory   |  | Episodic Memory  |  | Semantic Memory  | ||
||  | - Current session|  | - Past sessions  |  | - Facts & rules  | ||
||  | - Active context |  | - Conversations  |  | - Entity data    | ||
||  | - Task state     |  | - Events/actions |  | - Relationships  | ||
||  +------------------+  +------------------+  +------------------+ ||
+=====================================================================+
         |                       |                       |
+--------v-----------------------v-----------------------v--------+
|                     STORAGE ENGINES                              |
|                                                                  |
|  +-----------+  +-----------+  +-----------+  +-----------+     |
|  | SQLite    |  | Vector DB |  | Knowledge |  | File      |     |
|  | FTS5      |  | Embeddings|  | Graph     |  | System    |     |
|  +-----------+  +-----------+  +-----------+  +-----------+     |
+------------------------------------------------------------------+
         |
+--------v---------------------------------------------------------+
|                     RETRIEVAL LAYER                               |
|  [Semantic Search] [Full-Text Search] [Graph Query] [Hybrid]     |
+------------------------------------------------------------------+
```

---

## Memory Systems

### Agent Memory Platforms

| System | Storage | Search | Features |
|---|---|---|---|
| **SQLite + FTS5** | Local file | Full-text + keyword | Fast, zero-dependency, production-ready |
| **Vector Embeddings** | Local/Cloud | Semantic similarity | Meaning-based retrieval, fuzzy matching |
| **Knowledge Graphs** | SurrealDB/Neo4j | Graph traversal | Entity relationships, temporal reasoning |
| **DuckDB** | Local file | SQL analytics | Fast analytical queries across large datasets |
| **HDF5** | Local file | Array-based | High-performance scientific data storage |

### Memory Lifecycle
```
1. CAPTURE    --> Extract facts, decisions, preferences from interactions
      |
2. PROCESS    --> Classify, tag, embed, link to existing knowledge
      |
3. STORE      --> Write to appropriate storage engine (vector, graph, FTS)
      |
4. CONSOLIDATE --> Periodic review: merge duplicates, prune stale entries
      |
5. RETRIEVE   --> Query by semantic similarity, keyword, or graph traversal
      |
6. APPLY      --> Inject relevant context into current task/conversation
```

---

## Vector Search & RAG

### Embedding Pipeline
```
Document/Note --> Chunk (512 tokens) --> Embed (Ollama/OpenAI) --> Store in Vector DB

Query --> Embed --> Nearest Neighbor Search --> Top-K Results --> LLM Context Injection
```

### Embedding Models

| Model | Type | Dimensions | Best For |
|---|---|---|---|
| **Ollama (local)** | Self-hosted | 384-1024 | Private data, no API cost |
| **OpenAI ada-002** | Cloud API | 1536 | General purpose, high quality |
| **sentence-transformers** | Local | 384-768 | Research, multilingual |
| **nomic-embed** | Local/Cloud | 768 | Balanced quality and speed |

### RAG Pipeline Configuration
```
RAG Pipeline:
  
  Indexing (offline):
    1. Load documents (PDF, Markdown, notes)
    2. Chunk into segments (512 tokens, 50 token overlap)
    3. Generate embeddings for each chunk
    4. Store in vector database with metadata
  
  Retrieval (online):
    1. Embed user query
    2. Search vector DB for top-K similar chunks (K=5)
    3. Optionally re-rank results with cross-encoder
    4. Inject retrieved context into LLM prompt
    5. Generate answer grounded in retrieved documents
```

---

## Knowledge Graph

### Entity Types
- **People** -- Contacts, authors, team members with roles and relationships
- **Organizations** -- Companies, institutions with attributes and hierarchies
- **Projects** -- Active work with status, deadlines, and dependencies
- **Documents** -- Papers, notes, reports with citations and links
- **Concepts** -- Topics, technologies, methodologies with definitions
- **Events** -- Meetings, milestones, incidents with timestamps

### Relationship Types
```
Person --[WORKS_AT]--> Organization
Person --[AUTHORED]--> Document
Document --[CITES]--> Document
Project --[USES]--> Concept
Person --[COLLABORATES_WITH]--> Person
Event --[RELATED_TO]--> Project
Document --[ABOUT]--> Concept
```

### Graph Queries
- "Who has written about X?" -- Author discovery
- "What are the dependencies of project Y?" -- Dependency mapping
- "How are concept A and concept B related?" -- Relationship paths
- "What happened in the last week related to Z?" -- Temporal queries

---

## Cross-Session Continuity

### Session State Persistence
- Write-ahead log (WAL) protocol for crash recovery
- Checkpoint saves after every significant action
- Context anchor files for recovering from context compaction
- Agent teleport for migrating state between machines
- Sleep consolidation for periodic memory optimization

### Memory Consolidation
```
Active Session
    |
    v
Daily Consolidation (run nightly):
    - Merge duplicate entities
    - Update temporal metadata
    - Prune low-confidence memories
    - Strengthen frequently-accessed paths
    - Archive old episodic memories
    |
    v
Persistent Knowledge Base
```

---

## Failure Memory & Learning

| Memory Type | Purpose | Example |
|---|---|---|
| **Error patterns** | Track recurring failures | "API X returns 429 after 50 req/min" |
| **Fix recipes** | Successful resolution steps | "Run migration before deploying v2.3" |
| **Decision log** | Why choices were made | "Chose PostgreSQL over MongoDB for ACID" |
| **Innovation proposals** | Strategic improvement ideas | "Add caching layer to reduce API calls 60%" |

---

## Hybrid Search

The most effective retrieval combines multiple search methods:

```
User Query
    |
    +---> Vector Search (semantic similarity)  --> Results A
    |
    +---> FTS5 Search (keyword matching)       --> Results B
    |
    +---> Graph Query (relationship traversal) --> Results C
    |
Fusion Ranker:
    - Reciprocal Rank Fusion across A, B, C
    - Temporal boost for recent results
    - Source authority weighting
    - Diversity penalty for same-source results
    |
    v
Final Ranked Results
```

---

### Keywords
`knowledge management` `agent memory` `vector search` `RAG pipeline` `knowledge graph` `semantic search` `embeddings` `SQLite FTS5` `DuckDB` `Ollama` `cross-session memory` `persistent memory` `information retrieval` `entity tracking` `Zettelkasten` `hybrid search`
