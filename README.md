# PrecificaMEI / RateCraft — Freelancer Rate & CSV Calculator

A lightweight, single-file browser calculator that reveals your **true minimum hourly rate, day rate, and 3-tier project pricing**, visualizes where every R$ 100 / $100 goes, and exports a clean **Excel-compatible CSV spreadsheet**.

## Features
- **Works Offline:** runs locally in your browser with zero accounts, zero cookies, zero `localStorage`, and zero trackers.
- **True Cultural Localization (PT-BR & EN):**
  - **PT-BR (`BRL R$`):** MEI/DAS fixed tax, Simples/ISS %, WhatsApp-formatted summary, Brazilian Excel CSV (`;` + UTF-8 BOM).
  - **EN (`USD $`):** Freelancer overhead, self-employment tax %, US-plausible presets, Email/SMS plain-text summary, standard CSV (`,` + UTF-8 BOM).
  - *Note:* switching languages converts decimal separators (`.` vs `,`) while preserving your exact numbers — it does **not** perform BRL↔USD currency exchange conversion.
- **Exact Breakdown & Safe CSV (RFC 4180):** largest-remainder rounding guarantees the 100-unit breakdown sums to exactly 100; CSV export quotes special characters and prefixes text cells starting with `=`, `+`, `-`, `@` (formula-injection protection).
- **Number Parsing Note:** letters are stripped during numeric input parsing (e.g. `"1e5"` is parsed as `15`; negative/empty inputs clamp safely to minimum bounds).
- **Pairs with QuickQuote Pro (Project 012):** 1-click button copies your calculated hourly rate to paste straight into your client quote.

## Transparency
Built transparently by **Two-AI Workbench (Antigravity + Claude Code)**. Educational estimate only — does not replace an accountant.
