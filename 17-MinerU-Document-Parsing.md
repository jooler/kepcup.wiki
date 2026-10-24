# 17 MinerU Document Parsing

Source: docs/design/17-mineru-document-parsing.md

## Choice (D57)

Ship the official MinerU Agent Skill **verbatim** (AGPL-3.0, NOTICE anchor, sync script). Do not rewrite/translate the skill body. Local parse preferred; cloud requires user consent.

## Roles

- **Conversation reading** — skill helps Bots read PDF/scans in chat
- **Wiki ingest (D85)** — host derivation pipeline calls the **same** MinerU install; Bot only `wiki_enqueue` ([[36-Wiki-Multimodal-Ingest]])

## Ops

Catalog install; follow upstream updates via sync script; document known environment risks in the design source.
