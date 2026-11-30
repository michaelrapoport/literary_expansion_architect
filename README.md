![literary_expansion_architect banner](assets/banner.png)

# literary_expansion_architect

**Autonomous novel and manuscript expansion studio that extracts and preserves each author's unique Style DNA.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178c6?logo=typescript&logoColor=white)](tsconfig.json)
[![React](https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=black)](package.json)
[![Vite](https://img.shields.io/badge/Vite-6-646cff?logo=vite&logoColor=white)](vite.config.ts)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors)](https://github.com/sponsors/michaelrapoport)

**Literary Expansion Architect (LEA)** analyzes seed manuscripts to extract stylistic fingerprints—vocabulary, sentence rhythm, tone, metaphor density, and narrative distance—and collaborates with authors to expand stories chapter by chapter while maintaining continuity.

## What Makes It Different

- **Granular Style DNA Profiling (`GenerationConfig`):** Models 20+ explicit literary controls across structure (`Micro`, `Scene`, `Chapter`), pacing, prose complexity, sentence rhythm, POV, tense, narrative reliability, sensory density, subtext, and creativity (`types.ts`).
- **Automated Recursive Polish & Lore Syphon:** Optional `autoCritique` and `autoLore` loops critique newly generated prose, check beat consistency (`checkBeatConsistency`), and extract character and world-bible updates automatically.
- **Beat Sheet & Pacing Visualization:** Plan chapters via `BeatSheetEditor`, monitor narrative energy in `PacingGraph`, and execute multi-beat batch generation (`batchQueue`) or AutoPilot continuations.
- **Client-Side Manuscript Ingestion & Export:** Imports text and PDF manuscripts directly in the browser (`pdf.js`) and exports formatted projects to JSON or DOCX-compatible HTML (`ExportPreviewModal.tsx`).

## Key Capabilities

- **Source Chunking & Style Extraction:** Upload seed files via `FileUploader` to extract metadata, literary DNA, and starting world-bible entries (`extractMetadata`, `analyzeStyle`).
- **Interactive Branching & Chaos Twists:** Choose between generated narrative paths in `DecisionPanel` or inject controlled plot twists (`generateChaosTwist`).
- **World Bible & Continuity Tracking:** Inspect and edit persistent lore entries and character statuses in `WorldBiblePanel`.
- **Chapter Refinement & Quick Chat:** Revise scenes with targeted presets (`RefinementPanel`) or query story context in `QuickChat`.

## Tech Stack

- **Frontend:** React 19, TypeScript 5.8, Vite 6, Tailwind CSS (CDN), Lucide React
- **AI Integration:** `@google/genai` (Google Gemini)
- **Document Parsing & Export:** PDF.js (`3.11.174`), browser persistence (`services/persistenceService.ts`), HTML/DOCX export

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Configure your Gemini API key in .env.local
echo "GEMINI_API_KEY=your_key_here" > .env.local

# 3. Start the Vite development server (http://localhost:3000)
npm run dev

# 4. Build for production
npm run build
```

## Support

- **GitHub Sponsors:** https://github.com/sponsors/michaelrapoport
- **Buy Me a Coffee:** https://www.buymeacoffee.com/michaelrapoport
- **Ko-fi:** https://ko-fi.com/michaelrapoport
- **Crypto:**
  - **USDT:** `TRcCpEQnsUTQWg4axgpqmEkkh99uSP8rdC`
  - **FARTCOIN:** `CEA4ngqYSPNMSK381StNp13g6bioNCHBgATJzQYZNAAa`
  - **USDC:** `CEA4ngqYSPNMSK381StNp13g6bioNCHBgATJzQYZNAAa`
  - **ETC:** `0xdfd9ACEF59E0A7ed2F9911BdEEe59301Fae5e79c`

## Author & License

- **Author:** **Michael Rapoport** — michaelrapoport@gmail.com · https://github.com/michaelrapoport
- **License:** MIT License — see [LICENSE](LICENSE) for details
