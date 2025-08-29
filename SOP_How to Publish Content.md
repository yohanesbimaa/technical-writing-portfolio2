---
title: SOP - How to Publish Content
author: Yohanes Bima Sakti
date: 2025-08-28
version: 1.0
tags: [SOP, Publishing, Media]
summary: This SOP explains the procedure for publishing content in an alternative media platform, from drafting to archiving.



---
# SOP: How to Publish Content
---
**Doc No: 001**

doc_no: 001

revision: 01

effective_date: 2025-08-28

owner: Technical Writer

---


## Prerequisites 

## Roles & Responsibilities

| Role            | Responsibility                           |
|-----------------|------------------------------------------|
| Content Writer  | Drafting the content in markdown format  |
| Reviewer        | Fact-check and suggest revisions         |
| Approver        | Provide final sign-off                   |
| Publisher       | Upload content to platform               |

Pastikan dokumen 1-5 sudah disiapkan:

- [SOP: How to Publish Content](#sop-how-to-publish-content)
  - [Prerequisites](#prerequisites)
  - [Roles \& Responsibilities](#roles--responsibilities)
  - [Procedure:](#procedure)
    - [1: Create Draft File](#1-create-draft-file)
    - [1.1: Create a new file named 'draft title.md' in project folder](#11-create-a-new-file-named-draft-titlemd-in-project-folder)
    - [2 Review and Fact-check](#2-review-and-fact-check)
    - [3 Final Approval](#3-final-approval)
    - [4 Publish or Upload](#4-publish-or-upload)
    - [5 Archiving](#5-archiving)
    - [6 Process Flow](#6-process-flow)
  - [7 References](#7-references)
  - [8. Revision History](#8-revision-history)

## Procedure:
### 1: Create Draft File

### 1.1: Create a new file named 'draft title.md' in project folder

```bash
touch draft_title.md

1.1 Make a title.md file using the provided template
```

1.2 Add metadata at the top (YAML/line): title, author, date, tags, summary
```bash 

title: "How to Publish Content"
author: "Yohanes Bima Sakti"
date: 2025-08-28
tags: [writing, publishing, SOP]
summary: "Guide for publishing content from drafting to archiving."
```


1.3 Save in 'draft/<title-slug/'

### 2 Review and Fact-check
2.1 Editor reads the article(s) and gives inline commentaries (Google Docs/PR in Github)

2.2 Fact-checker in 3 mandatory sources, data and numbers verification

2.3 Revise accordingly

### 3 Final Approval
3.1 Editor gives "approval" sign

3.2 Technical Writer or publisher check the cheklist QA (link, alt text, and metadata)

### 4 Publish or Upload
4.1 Log in to CMS

4.2 Make a new post; write the title, slug, summary, upload hero image (format/size), paste the body from Markdown

4.3 Insert the image and alt text 

![Workflow](https://raw.githubusercontent.com/username/repo/branch/images/workflow.png)


4.4 Set category and tags, schedule publish (choose "publish now" or "scheduled publish")

### 5 Archiving
5.1 Save all the final document at *published*/ folder (Github repo)

5.2. Backup the final documents at Google Drive for audit

5.3 Export PDF article or save the final Markdown at *published*/ folder

5.4 Update the tracker (Trello or Notion) with live link and date

### 6 Process Flow


The diagram below illustrates the overall workflow from drafting to publishing.

```mermaid
flowchart TD
    A[Create Draft] --> B[Review & Fact-check]
    B --> C[Final Approval]
    C --> D[Publish/Upload]
    D --> E[Archiving]
```

## 7 References  

- [Google Developer Documentation Style Guide](https://developers.google.com/style) – Technical Guide for Writing from Google
- [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/welcome/) – Microsoft's official style guide for technical documentation
- [The Chicago Manual of Style Online](https://www.chicagomanualofstyle.org/home.html) – General reference for grammar, style, and writing format
- [Write the Docs Community](https://www.writethedocs.org/) – Global community for technical writer & open-source documentation
- [GitHub Markdown Guide](https://guides.github.com/features/mastering-markdown/) – Github's offical guide for Markdown
- [Markdown Guide](https://www.markdownguide.org/) — Reference for Markdown syntax.
- [GitHub Docs](https://docs.github.com/) — Guidelines for publishing repositories.
- [Mermaid Documentation](https://mermaid.js.org/) — Guide for creating diagrams in Markdown.

## 8. Revision History

| Version | Date       | Author           | Changes Made                |
|---------|-----------|------------------|-----------------------------|
| 0.1     | 2025-08-29 | Technical Writer | Initial draft created       |
| 0.2     | 2025-08-30 | Reviewer         | Added process flow diagram  |
| 1.0     | 2025-09-01 | Manager          | Approved for publication    |

