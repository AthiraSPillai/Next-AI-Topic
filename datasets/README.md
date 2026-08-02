# Gita Psychology Dataset

Synthetic fine-tuning examples for a reflective modern life and work questions assistant.

The dataset is inspired by broad Bhagavad Gita themes such as duty, non-attachment, disciplined action, steadiness, self-observation, character, surrender, and integrated purpose. It does not quote scripture, cite verses, or copy any translation. The answers use modern coaching and psychology language while preserving the underlying philosophical arc.

Files:

- `gita_psychology_modern_work_sft_306.jsonl`: main supervised fine-tuning dataset with 306 chat examples. It covers 18 broad Gita thematic arcs across 17 modern life/work contexts.
- `gita_psychology_theme_coverage.json`: coverage map for the 306-example dataset.
- `gita_psychology_sft.jsonl`: smaller starter SFT dataset.
- `gita_psychology_eval_prompts.jsonl`: held-out prompts for before/after evaluation.

Question style:

- Modern work and life questions.
- Career purpose, promotion anxiety, burnout, manager conflict, layoffs, imposter syndrome, procrastination, ethical dilemmas, leadership pressure, remote work loneliness, social media validation, relationships, money stress, and productivity pressure.

Answer style:

- Modern, practical, psychologically grounded.
- No scripture quotes.
- No verse citations.
- No religious commentary tone unless the user explicitly asks.
- Warm, concise, non-dogmatic.
- Not a replacement for therapy, medical care, legal advice, or crisis support.

Recommended tutorial model:

- `Qwen/Qwen2.5-0.5B-Instruct`
- LoRA or QLoRA on Google Colab
