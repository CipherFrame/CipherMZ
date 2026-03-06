# CipherMZ

PE X-Ray for rapid static triage of Windows executables and embedded PE content.

## Overview

CipherMZ is a binary triage console focused on EXEs, DLLs, drivers, MSIs, and arbitrary carrier files that may contain embedded PE payloads. It combines PE carving, structure review, signature analysis, and operator-focused verdicts so defenders can quickly decide whether a binary looks ordinary, suspicious, tampered, or worth deeper reverse engineering.

`MZ` is the obvious nod to Windows executable headers and makes the repo name concise, memorable, and consistent with the current `Cipher...` family.

## Problem It Solves

PE investigation often means bouncing among multiple utilities just to answer basic trust and structure questions. CipherMZ centralizes those answers by combining carving, metadata review, section visibility, signature reasoning, and comparative analysis in a single workflow.

## Target Tooling

- `pecheck.py`
- `AnalyzePESig`
- `file-magic.py`
- `strings.py`
- optional YARA integration
- optional hash, imphash, and fuzzy-hash modules

## Core Workflows

- Ingest binaries or arbitrary carrier files and look for embedded PE payloads.
- Display sections, imports, resources, overlays, timestamps, version metadata, and suspicious structure indicators.
- Explain signature state beyond valid or invalid by describing certificate presence, tampering clues, and odd signing patterns.
- Support side-by-side comparison across binaries with exportable hashes and metadata.
- Generate simple verdicts such as unsigned, tampered signature, embedded PE, high-risk imports, or likely loader.

## Key Features

- PE carving for documents, archives, blobs, and memory fragments
- Section, import, resource, and overlay visibility at a glance
- Signature analysis with analyst-readable reasoning
- Clean exports for carved payloads and metadata
- Comparison mode for known-good versus suspicious binaries

## Example Use Cases

- Triage a suspicious DLL flagged by Defender or EDR.
- Carve an embedded EXE out of a phishing attachment.
- Sanity-check vendor software signatures and trust signals.
- Determine whether random `MZ` content in logs is a real embedded executable.
- Reduce switching between sigcheck, ad hoc scripts, and hex viewers.

## Proposed Architecture

```text
Binary intake
  -> PE detection and carving
  -> metadata and structure analysis
  -> signature reasoning
  -> verdict and export layer
```

## Initial Deliverables

- Intake path for PE files and arbitrary carrier content
- PE structure summary and suspicious trait flags
- Signature analysis integration
- Carved payload export with hashes and metadata
- Operator-focused verdict generation

## Roadmap

1. Build PE intake, carving, and normalized metadata output.
2. Add structure views for sections, imports, resources, and overlays.
3. Integrate signature analysis and verdict generation.
4. Expand into comparison mode and optional hash or YARA modules.

## Status

Scaffold repository for the initial product definition and implementation planning.
