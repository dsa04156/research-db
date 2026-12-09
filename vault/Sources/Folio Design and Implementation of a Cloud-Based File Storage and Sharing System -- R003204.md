---
type: research-source
item_id: 3204
title: "Folio: Design and Implementation of a Cloud-Based File Storage and Sharing System"
source: "openalex"
published: "2026-12-03"
first_seen: "2026-12-09"
review_status: "pending"
canonical_key: "doi:10.5281/zenodo.24778282"
url: "https://doi.org/10.5281/zenodo.24778282"
generated_by: codex-research-db
aliases:
  - "Folio: Design and Implementation of a Cloud-Based File Storage and Sharing System"
topics:
  - "cloud-infrastructure"
---

# Folio: Design and Implementation of a Cloud-Based File Storage and Sharing System

[원문 열기](https://doi.org/10.5281/zenodo.24778282)

## 연결

- 주제: [[vault/Topics/Cloud infrastructure]]
- 최초 수집: [[vault/Daily/2026-12-09|2026-12-09]]
- 수집 채널: `openalex`
- 검토 상태: `pending`
- Zotero: created (`RSMFKI5M`)
- 발행일: 2026-12-03
- 저자: Lucky, Palak, Ananaya, G Geetanjali
- 식별자: `doi:10.5281/zenodo.24778282`

## 요약·초록

Folio is a full-stack cloud-based file storage and management system, similar in concept to Google Drive, built with Next.js, PostgreSQL (hosted on Neon), Prisma ORM, Cloudinary, and NextAuth.js. This paper presents its design, implementation, and evaluation. The system separates relational metadata, stored in PostgreSQL, from binary file storage, which is handled by Cloudinary's CDN. Users sign in through Google OAuth 2.0 and can upload and download files, organize them in nested folders, star items, move files to a trash with restore and permanent delete, and share files through tokenized public links. Each user has a 200 MB storage quota that is enforced on the server. Uploads use a signed workflow in which the client sends files directly to Cloudinary, so the application server never handles binary data. The interface is built with Tailwind CSS and adapts to desktop, tablet, and mobile screens. The evaluation covers API response times, upload performance by file size, storage quota enforcement, responsive layout, functional testing, cross-browser compatibility, and an informal usability study with university students. The paper also discusses security, limitations, and future work such as offline sync, client-side encryption, and collaborative workspaces. The work shows that a serverless stack can support a working cloud storage application without dedicated backend infrastructure. It was developed as part of the Integrated Project (22CS038) course at Chitkara University, Punjab, under the guidance of Prof. (Dr.) Rajat Takkar.

## 내 메모
