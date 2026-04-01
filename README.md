# Retirement Planning Model

This repository is the active home for Marc & Lori's retirement planning model.

## Purpose

This repo is intended to become the single source of truth for planning and testing:

- Retirement timing
- Roth conversion strategy
- RMD glidepath
- Medicare / VA / IRMAA interactions
- Housing transition from Indio to Prescott
- Liquidity and brokerage draw planning
- Long-term tax and cash-flow projections

## Repository Structure

- `current/` — active workbook and active supporting files only
- `archive/` — prior repos, retired models, experiments, and superseded files
- `docs/` — planning assumptions, model logic, and operating notes

## Working Rule

Only one active workbook should live in `current/` at a time.

Recommended filename:

`current/retirement_model_master.xlsx`

Use Git history for versioning rather than keeping many duplicate workbook files.

## Current Planning Baseline

- Modeling start year: 2026
- Filing status: MFJ
- Target retirement date: 3/15/2027
- Move coincides with retirement
- Lori age in 2026 model year: 58
- Marc SS: $60,408/year starting at age 70
- Lori SS: $39,312/year starting at age 67
- Starting IRA: $2.21M
- Starting Roth: $317K
- Starting Brokerage: $475K
- VA income (initial): $18,800/year
- Indio sale assumption: $850,000
- Indio selling cost assumption: 6%
- Remaining Indio mortgage: $160,000
- Prescott purchase assumption: $750,000
- Prescott financing: 20% down, 6.0% 30-year fixed
- Indio proceeds strategy: Option A
  - 50% to Prescott paydown
  - 50% to liquidity / brokerage buffer

## Notes

This package provides the repo structure and documentation scaffolding.
The active workbook should be added to `current/` once the spreadsheet model is finalized.
