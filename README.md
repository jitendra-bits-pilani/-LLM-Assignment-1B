# LLM Assignment 1B — Domain LLM Adaptation & Production Optimization

**Group 9 — Variant 3: Regulatory Compliance Q&A Assistant (RBI / SEBI / Basel III / FATF / IRDAI)**

| Name | BITS ID |
|------|---------|
| Jitendra Rajput | 2025aa05145 |
| Ghanshyam Desai | 2025aa05217 |
| Navin Kumar | 2025aa05872 |
| Sravani Saluru | 2025ab05184 |

## Pipeline
Regulatory PDFs → page-wise `.txt` → cleaning (length / dedup / language) → instruction JSONL →
QLoRA (Adapter B, r=16, α=32) → decoding strategies → speculative decoding → 4-bit NF4 + cost per 1M tokens

## Models
- Target: `Qwen/Qwen2.5-1.5B-Instruct`
- Draft (speculative decoding): `Qwen/Qwen2.5-0.5B-Instruct`
- Hardware: Google Colab T4 (₹3.50/hr used for cost)

## How to run
1. Open `Group9_Assignment1B_Regulatory_Compliance_LLM.ipynb` in Colab with a T4 GPU.
2. Run all cells. PDFs that fail to download can be uploaded into `raw_pdfs/` with the upload cell.
3. Outputs: `domain_corpus/*.txt`, `instruction_dataset.jsonl`, `outputs/` (CSVs, adapter).
