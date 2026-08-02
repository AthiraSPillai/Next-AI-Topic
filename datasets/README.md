# Gita Psychology Dataset

Synthetic fine-tuning examples for a reflective life-questions assistant.

The dataset is inspired by broad Bhagavad Gita themes such as duty, non-attachment, disciplined action, steadiness, self-mastery, and purpose. It does not quote scripture or copy any translation. Answers blend those themes with modern psychology ideas such as values-based action, emotional regulation, acceptance, cognitive defusion, grief support, and self-compassion.

Files:

- `gita_psychology_sft.jsonl`: supervised fine-tuning chat examples using a `messages` format.
- `gita_psychology_eval_prompts.jsonl`: held-out prompts for before/after evaluation.

Safety style:

- Warm and practical.
- Non-dogmatic.
- No scripture quotes.
- Not a replacement for therapy, medical care, or crisis support.
- Encourages professional support for severe grief, anxiety, burnout, or safety concerns.

Recommended tutorial model:

- `Qwen/Qwen2.5-0.5B-Instruct`
- LoRA or QLoRA on Google Colab
