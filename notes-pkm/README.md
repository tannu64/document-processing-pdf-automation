# Notes & Personal Knowledge Management

**Obsidian, Apple Notes, Bear, Notion, Craft, BookStack, Anki, and Cross-Platform Note Synchronization**

---

## Overview

The Notes & PKM module integrates with every major note-taking application and personal knowledge management system. It enables AI agents to create, search, update, and organize notes across platforms -- building a persistent knowledge layer that survives across sessions and serves as the foundation for intelligent information retrieval.

---

## Supported Platforms

| Platform | Access Method | Capabilities | OS |
|---|---|---|---|
| **Obsidian** | CLI (memo) + File System | Full CRUD, daily notes, linking, archival | All |
| **Apple Notes** | memo CLI | Create, search, manage notes | macOS |
| **Bear** | grizzly CLI | Create, search, tag management | macOS/iOS |
| **Notion** | Private API + Official API | Pages, databases, blocks, search, comments | All |
| **Craft** | REST API | Full CRUD for documents and spaces | macOS/iOS |
| **BookStack** | REST API | Wiki pages, shelves, chapters, books | Self-hosted |
| **UpNote** | x-callback-url | Note and notebook management | macOS/iOS |
| **Flomo** | Webhook | Quick note capture via inbox webhook | All |
| **Cubox** | Open API | Web page and memo saving | All |
| **Google Keep** | CLI | Notes, lists, labels, search | All |
| **Anki** | AnkiConnect REST API | Flashcard deck management, spaced repetition | All |
| **Alexandrie** | App API | Note-taking app interaction | All |
| **Dnote** | CLI | Save, retrieve, manage notes | All |

---

## Note Operations

### Universal Note Interface

```
+----------------------------------------------------------+
|                 UNIFIED NOTE API                          |
+----------------------------------------------------------+
|                                                          |
|  create(title, content, tags, notebook)                  |
|  read(id | search_query)                                 |
|  update(id, content, tags)                               |
|  delete(id)                                              |
|  search(query, filters)                                  |
|  list(notebook, tags, date_range)                        |
|  tag(id, tags)                                           |
|  link(source_id, target_id)                              |
|  export(id, format)                                      |
|                                                          |
+----------------------------------------------------------+
         |              |              |
    +----v---+    +----v---+    +----v---+
    |Obsidian|    | Notion |    |  Bear  |    ... (N platforms)
    +--------+    +--------+    +--------+
```

---

## Obsidian Integration

### Daily Notes Workflow
```
1. Create daily note from template (date, headers, tags)
2. Append meeting notes, tasks, and insights throughout day
3. Auto-link mentions of people, projects, and concepts
4. Archive yesterday's note to past-days/ folder
5. Generate weekly review from daily note summaries
```

### Vault Operations
- Create and edit notes with full Markdown support
- Bidirectional link creation and management (`[[wiki-links]]`)
- Tag-based organization with nested tag hierarchies
- File and folder management within the vault
- Template instantiation for consistent note structure
- Graph view data extraction for knowledge mapping
- Plugin interaction via community plugin APIs

---

## Notion Integration

### Database Operations
```
Notion Database Workflow:

  CREATE database --> Define properties (text, select, date, relation)
       |
  INSERT records  --> Populate from API data, CSV import, or manual entry
       |
  QUERY           --> Filter, sort, and aggregate with complex criteria
       |
  UPDATE          --> Modify properties, content blocks, relations
       |
  SYNC            --> Bidirectional sync with external data sources
```

### Content Block Types
- Paragraph, heading (H1-H3), bulleted/numbered lists
- To-do items with completion tracking
- Code blocks with syntax highlighting
- Toggle blocks for collapsible content
- Tables, databases (inline and full-page)
- Callouts, quotes, dividers
- Images, videos, embeds, bookmarks
- Page mentions and date mentions

---

## Anki Flashcard Integration

- Create decks and add cards programmatically
- Support for basic, cloze, and image occlusion card types
- Bulk card import from structured data (CSV, JSON)
- Tag-based card organization
- Study statistics retrieval and analysis
- Spaced repetition schedule management
- Perfect for converting research notes into learning material

---

## Cross-Platform Synchronization

```
+------------------+
| Change Detector  |
| - Poll for edits |
| - Webhook listen |
| - File watcher   |
+--------+---------+
         |
+--------v---------+
| Conflict Resolver|
| - Last-write wins|
| - Merge content  |
| - Flag conflicts |
+--------+---------+
         |
+--------v---------+
| Sync Engine      |
| - Obsidian <> Notion |
| - Bear <> Markdown   |
| - BookStack <> Wiki  |
+------------------+
```

### Sync Capabilities
- Obsidian vault to Notion database bidirectional sync
- Bear notes export to Markdown files for version control
- BookStack wiki content mirrored to local Markdown repository
- Cross-platform search that queries all connected platforms simultaneously
- Conflict detection and resolution for simultaneous edits

---

## RSS & Content Ingestion

| Source | Ingestion Method | Output |
|---|---|---|
| **RSS/Atom feeds** | Feed polling via OPML lists | Notes with summaries and links |
| **Blog updates** | blogwatcher monitoring | Alert notes with change summaries |
| **BBC News** | Section-based fetching | Categorized news notes |
| **Substack** | Newsletter parsing | Structured reading notes |
| **Podcasts** | Transcript extraction | Timestamped episode notes |

---

## Note Processing Agents

| Agent | Function |
|---|---|
| **Note Processor** | Summarize and analyze research notes |
| **Meeting-to-Action** | Convert meeting transcripts to decisions and action items |
| **Tweet Processor** | Extract and categorize insights from tweet links |
| **Daily Memory Save** | Review conversation history and persist key insights |
| **Dev Chronicle** | Generate narrative chronicles from git history |
| **Voice Notes Pro** | Transcribe and categorize voice memos |

---

### Keywords
`note-taking` `Obsidian` `Notion API` `Apple Notes` `Bear notes` `personal knowledge management` `PKM` `Anki flashcards` `BookStack` `Craft` `daily notes` `Zettelkasten` `knowledge base` `note synchronization` `wiki` `Markdown notes`
