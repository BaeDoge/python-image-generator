# Threads Carousel Studio

[한국어 문서](README.ko.md)

Threads Carousel Studio is a local Python workflow that selects eligible Coupang Partners products, plans a six-card carousel, generates illustrations on a local GPU, checks the text and images, and can publish the finished carousel to Threads.

The workflow combines product selection, LLM-assisted story planning, image generation, quality checks, layout composition, and optional publishing.

## Features

- Automatically selects products from configured Coupang Partners categories or accepts a search keyword/category.
- Analyses product information and plans a visual concept, tone, six-card storyboard, and image prompts.
- Checks generated copy for unsupported claims, prohibited wording, repeated content, and carousel structure.
- Generates illustration candidates using a local Stable Diffusion XL pipeline.
- Scores and selects image candidates using visual-quality checks and CLIP; an optional vision-language model can add semantic checks.
- Recreates failed scenes with simpler prompts.
- Composes six carousel images with captions, backgrounds, and the actual product image.
- Stores generation and verification results in verify.json and post.json.
- Publishes to Threads only after the configured checks pass, unless an explicit force override is supplied.

## Pipeline

~~~text
Coupang Partners product selection
              |
              v
       Product analysis
              |
              v
 Concept and six-card storyboard
              |
              v
      Text verification
              |
              v
 Local image candidate generation
              |
              v
 Image quality and semantic checks
              |
              v
  Carousel composition (6 images)
              |
              v
        Verification report
              |
              v
        Optional Threads post
~~~

## Requirements

- Windows is the primary supported environment.
- Python 3.11 or 3.12.
- uv
- NVIDIA GPU with a compatible CUDA-enabled PyTorch build for local image generation.
- Local LLM endpoint for story planning and copy verification.
- Coupang Partners API credentials for product discovery.
- Threads API credentials for publishing.
- Optional vision-language model endpoint for semantic image checks.

The project configuration currently pins the PyTorch wheel index to CUDA 12.4. Confirm that the installed NVIDIA driver and CUDA-enabled PyTorch build are compatible with the target machine.

## Installation

Clone the repository and install dependencies:

~~~powershell
git clone https://github.com/BaeDoge/python-image-generator.git
cd python-image-generator
uv sync
~~~

Create a local .env file from the example configuration:

~~~powershell
Copy-Item .env.example .env
~~~

Configure the local LLM endpoint, Coupang Partners credentials, Threads credentials, image-hosting settings, and any optional VLM endpoint in .env. Keep the populated file private and never commit it.

## Commands

Run the environment checks:

~~~powershell
uv run python main.py check
~~~

Generate and verify text only with demo data:

~~~powershell
uv run python main.py post --demo --no-image
~~~

Generate all six demo cards without publishing:

~~~powershell
uv run python main.py post --demo
~~~

Generate a carousel for the automatically selected product without publishing:

~~~powershell
uv run python main.py post --dry-run
~~~

Generate and publish after verification:

~~~powershell
uv run python main.py post
~~~

Optionally specify a product search keyword:

~~~powershell
uv run python main.py post --keyword "무선 청소기"
~~~

A Coupang category ID can also be supplied with the category option. Without a keyword or category, the selector rotates through configured categories and ranks eligible products.

## Product selection and content checks

Products are filtered using configured category rules and product attributes. Items matching the blocked keyword list, products without a usable image or URL, and products already marked as posted are excluded.

The planner creates a concept, tone, story structure, and visual prompts from the selected product information. Text verification checks the carousel structure, wording, unsupported claims, prohibited expressions, and consistency with the product details.

## Image generation and verification

The image pipeline generates multiple candidates for each scene using the local diffusion setup. Candidate selection includes:

- Basic image-quality checks.
- CLIP-based ranking.
- Optional semantic review through a vision-language model.
- One simplified-scene retry for failed image selections.

If a VLM is not configured, semantic image verification is not performed; candidate selection relies on the remaining quality checks and CLIP ranking. Review the final images before publishing.

## Output

Each run creates a timestamped folder under out/ containing:

- Six composed carousel images.
- verify.json with text/image verification results, warnings, and unresolved issues.
- post.json with the selected product, story plan, and generation metadata.

The output folder is the review point for dry runs and demo runs.

## Publishing

A normal post run uploads the composed images and publishes a Threads carousel after verification. The --dry-run and --demo options do not publish. Critical image-verification failures block publishing unless --force is explicitly used.

The post text and image panels include the configured Coupang Partners disclosure. Review the final caption and cards before publishing.

## Safety and content rules

- Product selection excludes configured regulated or high-risk categories and terms.
- The story prompt and text checks are designed to avoid fabricated personal testimonials, unsupported efficacy claims, and misleading product statements.
- The carousel identifies staged scenarios as illustrations where configured.
- Review product facts, generated copy, disclosure text, and image quality before publishing.

Automated checks reduce common issues but do not replace final human review.

## Tests

Run the unit tests without requiring a GPU or network:

~~~powershell
uv run python -m unittest discover -s tests -v
~~~

## Repository layout

~~~text
main.py             CLI entry point
bot/                Product selection, planning, image generation, checks, composition, and publishing
tests/              Offline unit tests
out/                Generated carousel images and verification reports (local)
data/               Local runtime data (local)
~~~

## License

See the repository's LICENSE file, if present, for applicable terms.
