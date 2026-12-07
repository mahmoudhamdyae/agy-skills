---
name: caveman-compression
description: >-
  Lossless semantic compression for LLM contexts using wilpel/caveman-compression.
  Use when compressing verbose prompts, docs, or context files while preserving
  all facts, numbers, names, dates, technical terms, and constraints.
---

# Caveman Compression

Lossless semantic compression for LLM contexts: strip predictable grammar, connectives, passive constructions, and filler words while keeping all unpredictable facts, numbers, technical terms, and constraints.

## Installed Location

- Plugin & Scripts: `/Users/mahmoudhamdyae/.gemini/config/plugins/caveman-compression`
- Python venv (with `spacy` + `en_core_web_sm`): `/Users/mahmoudhamdyae/.gemini/config/plugins/caveman-compression/.venv/bin/python`

## CLI Usage (Offline NLP Compressor)

```bash
/Users/mahmoudhamdyae/.gemini/config/plugins/caveman-compression/.venv/bin/python \
  /Users/mahmoudhamdyae/.gemini/config/plugins/caveman-compression/caveman_compress_nlp.py \
  compress "Your verbose text here"

# Compress a file to an output file:
/Users/mahmoudhamdyae/.gemini/config/plugins/caveman-compression/.venv/bin/python \
  /Users/mahmoudhamdyae/.gemini/config/plugins/caveman-compression/caveman_compress_nlp.py \
  compress -f input.txt -o output.txt
```

## Compression Rules (Manual / Prompt Mode)

- Remove predictable grammar (`a`, `the`, `is`, `are`), connectives (`therefore`, `however`, `because`), passive constructions, and filler words (`very`, `quite`, `essentially`).
- Preserve 100% of facts, numbers, names, dates, technical terms, code identifiers, file paths, and constraints.
