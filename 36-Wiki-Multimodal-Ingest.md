# 36 Wiki Multimodal Ingest

Source: docs/design/36-wiki-multimodal-ingest.md

## Status (D85)

Designed. D92 project wiki landed the **text ledger subset** + `removeSource`. Binary/derived pipeline still largely **not implemented**.

## Architecture

- Text originals under wiki `raw/`  
- Binary originals + keyframes outside git in `wiki-store/`  
- Git keeps `_assets` manifests and `_derived` text  
- Independent `wiki_derive` channel; lock-free derivation; dedupe by asset state  

Video P0 = ASR + keyframes. File source limit **2GB**. Missing ffmpeg/MinerU → `blocked` with inline guidance (no spent retries). Setting “Wiki media derivation” default on. Search: P0 FTS, P1 `wiki_vec`.
