<div align="center">

<img src="brand/colophon_social_preview.png" alt="Colophon Social Preview Banner" width="100%" />

# Colophon

### Manuscript in, typeset book out. Automated literary editing, art direction, and layout composition for ComfyUI.

By **Aarik Wells · [Form & Noise](https://github.com/FormAndNoise)**

[![ComfyUI](https://img.shields.io/badge/ComfyUI-Custom%20Nodes-7747B8?style=flat-square)](https://github.com/comfyanonymous/ComfyUI)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](pyproject.toml)
[![License: MIT](https://img.shields.io/badge/License-MIT-D45500.svg?style=flat-square)](LICENSE)

</div>

---

## What It Does

Colophon is a ComfyUI custom-node suite that splits illustrated book production into distinct editorial, art direction, and typesetting stages. Instead of chunking text arbitrarily or generating disconnected illustrations, the pipeline routes a manuscript through LLM editorial nodes, binds visual style anchors to scene prompts, and composes formatted pages with typography, margins, drop caps, and front matter.

![Colophon ComfyUI Workflow](screen.png)

## What Works Today

- **27 registered ComfyUI nodes**: Covers editorial pagination (`Literary Editor`), style/character binding (`Editorial Art Director`), page typesetting (`Layout Compositor`), front matter generation (`Front Matter Generator`), global book configuration (`Master Book Control`), and legacy `BookTools` utility nodes (`Image Text Overlay`, prompt scheduling, loop constructs, `End Queue`).
- **9 ready-to-load example workflows** in [`workflows/`](workflows/):
  - `minibook_editorial.json` (standard illustrated editorial pipeline)
  - `minibook_editorial_flux.json` (Flux model variant)
  - `minibook_editorial_bilingual.json` (bilingual book layout)
  - `minibook_editorial_cyoa.json` (choose-your-own-adventure branching)
  - `minibook_editorial_early_reader.json` (early reader formatting)
  - `minibook_editorial_madlibs.json` (fill-in-the-blank templates)
  - `minibook_editorial_raw_text.json` (direct raw manuscript ingestion)
  - `minibook_editorial_structured.json` (structured section input)
  - `minibook_editorial_workbook.json` (workbook layout)
- **Sample output PDF**: A generated example PDF is included at [`assets/weight of salt-claude4.7.pdf`](assets/weight%20of%20salt-claude4.7.pdf).
- **API-agnostic LLM routing**: Works with cloud APIs (such as OpenRouter) or local OpenAI-compatible endpoints.

*Naming note: Colophon was previously developed under the name MiniBook Studio; workflow JSON filenames in `workflows/` keep the `minibook_editorial_*.json` prefix for compatibility.*

## How It Was Tested

- **Automated QA suite**: 33 pytest test cases across `tests/test_smoke.py`, `tests/test_backend_regressions.py`, and `tests/test_frontend_fixes.py`, documented in [`AUDIT-SUMMARY.md`](AUDIT-SUMMARY.md) (covering 27 registered nodes, widget contracts, text-overflow rendering, and backend regressions).
- **Hardware validation**: Tested end-to-end inside ComfyUI on a local NVIDIA RTX 3060 (12 GB VRAM) with cloud LLM routing via OpenRouter to produce full PDF books (see `assets/`).
- **CI verification**: GitHub Actions ([CI workflow](https://github.com/FormAndNoise/Colophon/actions)) runs `compileall`, `flake8` (`E9,F`), the 27-node import smoke test, and the full 33-test `pytest` suite on Python 3.11 and 3.12. Note: this fork is distributed via Git clone rather than the upstream ComfyUI Registry listing.

---

## Installation & Quick Start

### System Requirements

- ComfyUI (recent build)
- Python 3.10+
- Python packages declared in [`pyproject.toml`](pyproject.toml): `torch`, `Pillow`, `numpy`, `requests`, `fontTools`

### Install Into ComfyUI

1. Open your ComfyUI `custom_nodes` directory and clone this repository:
   ```bash
   cd ComfyUI/custom_nodes
   git clone https://github.com/FormAndNoise/Colophon.git
   ```
2. Install the package dependencies using your ComfyUI Python environment:
   ```bash
   pip install -e Colophon
   ```
3. Install companion community nodes via **ComfyUI Manager** if using the example workflows:
   - `comfyui-llm-toolkit` (LLM API provider configuration)
   - `ComfyUI_IPAdapter_plus` (character consistency / FaceID)
4. Restart ComfyUI.

### Run a Workflow

1. Drag [`workflows/minibook_editorial.json`](workflows/minibook_editorial.json) (or [`workflows/minibook_editorial_flux.json`](workflows/minibook_editorial_flux.json) for Flux) onto the ComfyUI canvas.
2. Configure your API key or local endpoint in the LLM provider node.
3. Enter a story or theme into the input node and queue the prompt.

---

## Core Node Groups

- **Literary Editor**: Reads a manuscript and emits a JSON pagination plan based on dramatic beats and chapter breaks.
- **Editorial Art Director**: Extracts illustration cues from the pagination plan and merges them with global style and character anchors.
- **Layout Compositor**: Combines text arrays and rendered images into formatted pages with typography, drop caps, and margins.
- **Front Matter Generator**: Builds title pages, copyright colophons, dedications, and back-cover blurbs.
- **Master Book Control**: Central node for global themes, trim formats, art styles, and character descriptions.
- **Utility Nodes (from `ComfyUI-Book-Tools`)**: `Image Text Overlay`, prompt scheduling, loop constructs (`Loop`, `LoopStart`, `LoopEnd`), and `End Queue`.

---

## Attribution & Provenance

Colophon builds on the MIT-licensed [`ComfyUI-Book-Tools`](https://github.com/Big-Idea-Technology/ComfyUI-Book-Tools) repository by **Big-Idea-Technology** (Copyright (c) 2024 Big-Idea-Technology), which provides the foundational utility nodes and original repository scaffold. The editorial LLM orchestration, art direction, layout composition, front matter nodes, and workflows were designed and added for Colophon.

## Role & Development Method

**Aarik Wells · [Form & Noise](https://github.com/FormAndNoise)**

I directed the product design, technical constraints, workflows, and verification for this project. AI systems generated the source code; I do not hand-write the implementation. I test each build against real workflows, log failures, and direct remediation—often using independent cross-model reviews as an extra check, not a guarantee.

## License & Bundled Fonts

- **Source code**: [MIT License](LICENSE) — Copyright (c) 2024 Big-Idea-Technology; Copyright (c) 2025-2026 Aarik Wells (Form & Noise).
- **Bundled fonts (`fonts/`)**: Redistributed under their respective upstream licenses (SIL OFL-1.1, Bitstream Vera/DejaVu, GNU GPL v3 with Font Exception, and Apache-2.0). See [`fonts/THIRD_PARTY_FONT_LICENSES.md`](fonts/THIRD_PARTY_FONT_LICENSES.md) for individual copyright notices and terms.
