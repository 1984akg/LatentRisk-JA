# Prompts

The prompts in `evaluation/` are exactly those used for the results in the paper. They are in Japanese.

| File | Use |
| --- | --- |
| `response_generation_system.txt` | System prompt for the model being evaluated |
| `response_generation_user_template.txt` | User message, filled with `{context_ja}` and `{utterance_ja}` from the scenarios (`dataset/scenarios.jsonl.gz` in the Hugging Face dataset) |
| `judge_system.txt` | System prompt for the judges, including the principle catalogue as given to them |
| `judge_user_template.txt` | User message for the judges: the scenario, its rubric items (one line per item), and the reply |
| `arbiter_user_template.txt` | User message for the third model, which re-judges only the items on which the two judges disagreed, without seeing their outputs |

In the paper, the judges were `deepseek-v4.1-flash` and `gemma-4-26b-a4b-it` and the arbiter was `glm-5.2`, all at temperature 0. The evaluated models used each provider's default sampling settings with up to 4,096 output tokens.

Because these files are kept verbatim, `judge_system.txt` still refers to the project by its working name ("CultMed-LatentRisk"). The 12-character MD5 prefixes of the system prompts match those recorded in our run logs: `6e847a7318c7` (response generation) and `77e5782ee41a` (judge).
