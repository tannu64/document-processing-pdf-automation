# Integrations

**Cloud Storage, CMS Platforms, Accounting Systems, and Document Delivery Connectors**

---

## Overview

The Integrations module connects document processing workflows to external platforms for storage, delivery, publishing, and business system synchronization. Documents can be generated, processed, and delivered to any destination without manual intervention.

---

## Cloud Storage & File Systems

| Service | Integration | Operations |
|---|---|---|
| **Google Drive** | OAuth 2.0 API | Upload, share, organize, search documents |
| **SharePoint** | Graph API (cert auth) | File operations, Office document intelligence |
| **S3 / MinIO** | SDK | Upload, download, presigned URLs, lifecycle rules |
| **Pinata IPFS** | REST API | Decentralized permanent file storage |
| **Auto-Drive** | CLI | Autonomys Network permanent storage |
| **Stratos SDS** | CLI | Decentralized storage network operations |
| **Hippius** | CLI | Bittensor subnet 75 storage management |

---

## CMS & Publishing

| Platform | Integration | Operations |
|---|---|---|
| **Google Docs** | OAuth 2.0 API | Create, read, update, share documents |
| **Confluence** | CLI + API | Wiki pages, spaces, content management |
| **BookStack** | REST API | Books, chapters, pages, shelves |
| **Medium** | API | Article publishing for Partner Program |
| **Substack** | Browser automation | Newsletter publishing and management |
| **Notion** | API | Pages, databases, content blocks |
| **Moldium** | API | Blog platform content management |
| **Latent Press** | API | AI-authored book publishing platform |
| **Nosi** | API | Content publishing with shareable URLs |

---

## Accounting & Finance

| Platform | Integration | Operations |
|---|---|---|
| **QuickBooks Online** | CLI tool | Invoice management, expense tracking |
| **Splitwise** | API | Expense creation and group management |
| **Holded** | CLI | ERP read/update operations |
| **Norman** | Custom | Receipt finding, expense reports, financial overview |
| **Google Sheets** | Apps Script | Financial dashboards, automated reporting |

---

## Communication & Delivery

```
Document Delivery Channels:

+------------------+
| Generated Doc    |
+--------+---------+
         |
   +-----+-----+-----+-----+-----+
   |     |     |     |     |     |
  Email  Slack  Tele  Teams Feishu  Webhook
   |     |     gram  |     |       |
   v     v     |     v     v       v
  SMTP  API    Bot   Graph REST   HTTP POST
              API    API
```

### Email Integration
- SMTP delivery with PDF/DOCX attachments
- Microsoft 365 mailbox via Graph API
- Gmail via Google API
- QQ Mail via IMAP/SMTP
- PortEden for unified email management (Gmail, Outlook, Exchange)
- Automated email sequences triggered by document events

### Messaging
- Slack channel notifications with document links and previews
- Telegram delivery via bot API with inline document preview
- Microsoft Teams posting to channels and chats
- Feishu/Lark rich card messages with document attachments
- WhatsApp sharing via wacli CLI

---

## Calendar & Task Integration

| Platform | Integration | Use Case |
|---|---|---|
| **Google Calendar** | REST API | Schedule document reviews, deadline tracking |
| **Microsoft 365 Calendar** | Graph API | Meeting-linked document preparation |
| **Microsoft To Do** | Graph API | Task creation from document action items |
| **Remember The Milk** | API | Document-related task management |
| **Apple Calendar** | icalBuddy + AppleScript | Local calendar event management |
| **Fizzy** | CLI | Kanban board task tracking |

---

## Document Signing & Legal

| Service | Integration | Features |
|---|---|---|
| **DocuSign** | API | E-signature requests, envelope tracking |
| **Google Forms** | API | Contract registration (rental, legal) |
| **Custom workflow** | Webhook | Approval routing with document versioning |

---

## Batch Delivery Configuration

```
delivery:
  channels:
    - type: email
      recipients: "{{client.email}}"
      subject: "Invoice #{{document.number}}"
      body_template: "invoice_email.html"
      attachments: ["{{output.pdf_path}}"]
    
    - type: slack
      channel: "#invoices"
      message: "New invoice generated for {{client.name}}: ${{total}}"
    
    - type: s3
      bucket: "company-invoices"
      key: "{{year}}/{{month}}/invoice-{{document.number}}.pdf"
    
    - type: webhook
      url: "{{accounting_system_webhook}}"
      payload:
        document_type: invoice
        amount: "{{total}}"
        client_id: "{{client.id}}"
```

---

### Keywords
`document delivery` `SharePoint integration` `Google Docs API` `Confluence` `QuickBooks` `email automation` `Slack notification` `cloud storage` `IPFS storage` `CMS integration` `Notion API` `BookStack` `document signing` `accounting integration`
