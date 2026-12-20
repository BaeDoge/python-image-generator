# Threads Carousel Studio

[한국어 README](README.ko.md)

Threads Carousel Studio is a Python workflow for planning short-form carousel content, generating images locally, validating copy and visual candidates, and composing a six-card result.

The public project documentation focuses on the content-generation pipeline and its technical implementation. Account-specific integration settings and publishing operations are intentionally excluded.

## Features

- Turns topic information into a content concept, tone, six-card storyboard, and image prompts.
- Generates multiple image candidates using a local Stable Diffusion XL pipeline.
- Checks copy structure, repeated wording, unsupported claims, and prohibited expressions.
- Runs basic image-quality checks and CLIP-based candidate ranking.
- Supports optional semantic image review with a vision-language model.
- Retries scenes that fail validation with simplified prompts.
- Composes six images with captions and visual elements.
- Saves generation metadata and verification reports for review.

## Pipeline

```text
Topic and supporting information
              │
              ▼
LLM-assisted content planning
  ├── Concept and tone
  ├── Six-card storyboard
  └── Scene prompts
              │
              ▼
Local SDXL image generation
              │
              ▼
Candidate validation
  ├── Basic image quality
  ├── CLIP ranking
  └── Optional VLM review
              │
              ▼
Six-card layout composition
              │
              ▼
Images and verification reports
```

## Technical Implementation

### Content planning and copy validation

The planning stage converts topic information into a consistent sequence of cards. Text checks review the card structure, repetition, unsupported statements, and prohibited wording before the copy is used in the final layout.

### Local image generation

The image pipeline uses PyTorch, Diffusers, and Stable Diffusion XL in a CUDA-capable local environment. Multiple candidates can be generated for each scene so that the validation step can compare alternatives.

### Candidate selection and retries

Basic image checks and CLIP-based ranking are used to identify candidates for review. A vision-language model can optionally provide an additional semantic check. When the configured checks fail, the scene prompt can be simplified and generated again.

### Output and traceability

Each run stores the composed six-card images together with JSON metadata and verification results. This makes it possible to inspect the content plan, warnings, and selected candidates without relying on an external publishing step.

## Requirements

- Windows is the primary supported environment.
- Python 3.11 or 3.12.
- uv.
- NVIDIA GPU with a compatible CUDA-enabled PyTorch build for local image generation.
- An optional OpenAI-compatible LLM endpoint for planning and copy review.
- An optional vision-language model endpoint for semantic image review.

## Setup

```powershell
uv sync
```

Run a local environment check:

```powershell
uv run python main.py check
```

Generate demo output without external distribution:

```powershell
uv run python main.py post --demo
```

Generate a non-publishing preview using the configured local environment:

```powershell
uv run python main.py post --dry-run
```

Run offline tests:

```powershell
uv run python -m unittest discover -s tests -v
```

## Repository Structure

```text
main.py             CLI entry point
bot/                Planning, image generation, validation, and composition
tests/              Offline unit tests
out/                Generated cards and verification reports (local)
data/               Local runtime data (local)
```

## Takeaways

This project gave me practical experience connecting LLM-based planning with local image generation and automated quality checks. The main engineering work was building a repeatable pipeline that can identify weak outputs, retry selected scenes, and preserve enough metadata for human review.
