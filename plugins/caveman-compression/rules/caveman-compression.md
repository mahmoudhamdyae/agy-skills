---
trigger: always_on
description: Apply lossless semantic compression (caveman-compression) when summarizing or compressing LLM context files, and use the installed caveman_compress_nlp.py CLI when compressing large text/context files.
---

## caveman-compression

Lossless semantic compression is installed globally at `/Users/mahmoudhamdyae/.gemini/config/plugins/caveman-compression`.

- When compressing context files, memory/doc files, or verbose prompts, strip predictable grammar, connectives, and filler while preserving all facts, numbers, names, dates, technical terms, code identifiers, file paths, and constraints.
- For automated offline file/text compression, run:
  `/Users/mahmoudhamdyae/.gemini/config/plugins/caveman-compression/.venv/bin/python /Users/mahmoudhamdyae/.gemini/config/plugins/caveman-compression/caveman_compress_nlp.py compress -f <input> -o <output>`
