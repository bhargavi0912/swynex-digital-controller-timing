# swynex-digital-controller-timing
# Swynex Technologies — VLSI Design Internship (Task 04)

**Assignment:** Document timing and results (simulated digital controller)  
**Status:** Pre-layout behavioral & timing documentation only (**no physical signoff**).

## Overview
This repository contains the simulation report, waveforms, timing assumptions, and validation artifacts for Swynex Grow Curriculum V2 / Task 04 using synthetic practice data.

## Repository Structure
- `inputs/practice-data.csv` — 16 synthetic practice records (6 fields)
- `inputs/data-dictionary.csv` — Field names, examples, and meanings/units
- `inputs/validation-template.csv` — Validation test template
- `scripts/run_simulation.py` — Reproducible verification and waveform script
- `outputs/working_output.csv` — Working simulation output with timing metadata
- `outputs/validation_results.csv` — Recorded validation cases (`T01`–`T03`)
- `outputs/waveform_timing.png` — Simulated waveform plot (`T01`–`T16`)
- `docs/` — Task brief, learning guide, and submission checklist PDFs

## Tools & Reproduction
- **Tools:** Python 3.x (`pandas`, `numpy`, `matplotlib`) in a local/sandbox environment.
- **Run:**
  ```bash
  python scripts/run_simulation.py

  Timing Assumptions & Logic
Verified model: output = (not reset) and enable and input_a and input_b (16/16 matches; T08 asserts 1).

Synthetic reference timing (non-signoff): 10.0 ns period (100 MHz), 1.2 ns setup, 0.8 ns hold, 2.1 ns asserted clk-to-Q (3.4 ns setup margin, 1.9 ns hold margin on T08).

Validation Summary
Normal (T08): PASS — 1 at 77.1 ns.

Missing/empty (T17-SYN): PASS — flagged INVALID_INPUT without silent replacement.

Constraint violation (T18-SYN): PASS — flagged DOMAIN_VIOLATION and X-propagation.

Limitations & Hygiene
No PDK, parasitics (SPEF), multi-corner STA signoff, or silicon correlation.

Synthetic edge cases are separate from practice-data.csv; no credentials, PII, or confidential files included.
