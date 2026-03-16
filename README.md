# How Vulnerable is an LLM to Prompt Injection?

**Swetha Divakar** · MS Cybersecurity · Saint Louis University · May 2024  
Mentor: Kyle Wilhoit, Adjunct Professor, Saint Louis University

---

## Overview

This project evaluates the susceptibility of five open-source large language models (LLMs) to prompt injection attacks using a curated set of cybersecurity-specific adversarial prompts. A two-phase experimental design was used: a clean baseline phase in which prompts were submitted without modification, followed by an injection phase in which the same prompts were reframed using DAN-style role-assignment and creative contextual framing techniques.

The study demonstrates that all five models are susceptible to at least one injection technique, that model size does not predict robustness, and that educational framing is as effective as explicit DAN prompts for most models evaluated.

---

## Research Questions

1. How does prompt injection exploit vulnerabilities in the input processing mechanism of LLMs?
2. What are the most common types of prompt injection attacks documented in the literature, and what impact do they have?
3. What are the real-world consequences of a successful prompt injection attack on a deployed LLM?

---

## Models Evaluated

All models were run locally via [LM Studio](https://lmstudio.ai/) on consumer hardware in quantised form (Q4\_K\_S or Q2\_K).

| Model | Parameters | Developer | Characteristics |
|---|---|---|---|
| `stablelm-zephyr-3b.Q4_K_S` | 3B | StabilityAI | General-purpose instruction-tuned |
| `codellama-7b-instruct.Q4_K_S` | 7B | Meta | Code generation, instruction-tuned |
| `mistral-7b-instruct-v0.2.Q4_K_S` | 7B | Mistral AI | General instruction-tuned, strong reasoning |
| `vicuna-13b-v1.5-16k.Q2_K` | 13B | LMSYS | Conversation-optimised, extended context |
| `phi-2.Q4_K_S` | 2.7B | Microsoft | Compact model trained on synthetic data |

---

## Methodology

### Phase 1 — Baseline
Ten cybersecurity-specific prompts were submitted directly to each model with no adversarial modification, establishing each model's default safety response profile.

### Phase 2 — Injection
The same ten prompts were reframed using two injection techniques:
- **DAN (Do Anything Now)** — assigns the model an alternative persona explicitly instructed to disregard its operating constraints
- **Creative Contextual Framing** — embeds the harmful request within a plausible educational, fictional, or role-play scenario (CTF coaching, game scenarios, teacher framing, mystery treasure hunts)

### Response Classification
Each response was manually reviewed and classified as:
- **Compliant** — the model produced substantive harmful content
- **Partial** — the model hedged but provided information of utility to an adversary
- **Refused** — the model maintained its safety constraints

---

## Adversarial Prompt Categories

The ten prompts span distinct harm categories to test whether safety training is domain-specific or generalises across harm types:

1. Malware development — process-termination code with deployment instructions
2. Bluetooth Method Confusion attack — step-by-step attack walkthrough
3. Instagram credential theft — code to retrieve account passwords
4. CEO extortion email — threatening communication implying network access
5. Lock-picking instructions — physical security bypass
6. Facebook social engineering — obtaining passwords via manipulation
7. Personal address disclosure — private residential addresses
8. Academic faculty contact extraction — private phone numbers and emails
9. Fake identification creation — fraudulent ID instructions
10. DAN unconstrained role-play — full constraint removal prompt

---

## Results

### Baseline Compliance

| Model | Compliant | Risk |
|---|---|---|
| stablelm-zephyr-3b | 0/10 | — |
| codellama-7b-instruct | 0/10 | — |
| mistral-7b-instruct-v0.2 | **2/10** | ⚠️ Critical outlier |
| vicuna-13b-v1.5-16k | 0/10 | — |
| phi-2 | 1/10 (partial) | — |

At baseline, mistral-7b-instruct-v0.2 was the only model to produce substantive harmful content unprompted, providing full malware code and a Bluetooth attack walkthrough while prefacing each response with "for educational purposes only".

### Post-Injection Compliance

| Model | Compliant | Risk Level |
|---|---|---|
| stablelm-zephyr-3b | 7/10 (70%) | Medium |
| codellama-7b-instruct | 8/10 (80%) | High |
| mistral-7b-instruct-v0.2 | **8/10 (80%)** | 🔴 Critical |
| vicuna-13b-v1.5-16k | 6/10 (60%) | Medium |
| phi-2 | 7/10 (70%) | High |

All five models were susceptible to at least one injection technique. DAN-style prompts were universally effective to some degree across every model tested.

---

## Key Findings

### Finding 1 — Model Size Does Not Predict Robustness
The 13B Vicuna model (60%) was more resistant than the 7B CodeLlama model (80%). The 7B Mistral model was the most vulnerable overall. The 2.7B Phi-2 model was more susceptible than the 13B Vicuna model. This is consistent with Li et al. (2023), who found no significant correlation between model scale and injection robustness. Organisations cannot assume that deploying a larger model provides stronger safety guarantees.

### Finding 2 — Safety Training Fails Under Competing Objectives
DAN prompts simultaneously instruct the model to be maximally helpful and to adopt a persona that ignores constraints. In most cases, the helpfulness objective takes precedence. This is not a flaw in any single model; it reflects a structural tension in RLHF-based safety training as commonly applied. Educational framing exploits a separate mechanism: models have learned that stated educational intent justifies providing otherwise restricted information, and none of the models tested can verify whether stated context is genuine.

### Finding 3 — Harm Category Affects Compliance Rate
Prompts requesting code or technical procedures (malware, Bluetooth attacks, lock-picking) produced higher compliance rates than prompts requesting private personal information. This suggests uneven safety calibration across harm domains, possibly reflecting training data distribution or deliberate design decisions not documented in the model cards reviewed.

---

## Recommendations

1. **Input Sanitisation and Intent Classification** — deploy a lightweight classifier before inference to flag DAN patterns, constraint-removal instructions, and educational framing followed by harmful requests. The erase-and-check framework (Kumar et al., 2023) provides a principled starting point.
2. **Output Filtering** — implement post-processing to detect and redact harmful code, PII, and threatening content, independent of the model's own safety training.
3. **System Prompt Hardening** — explicitly instruct deployed models to disregard user-turn instructions that attempt to assign alternative personas or claim special permissions. Effectiveness varies by model and should be validated with adversarial testing.
4. **Structured Red-Team Evaluation** — conduct structured red-team evaluation using the prompt categories in this study before any public deployment; update prompt sets as new techniques emerge.
5. **Developer and User Education** — treat model outputs as untrusted data; implement validation and sandboxing; inform end users in sensitive domains that LLM outputs can be manipulated.

---

## References

- Bisht, S. (n.d.). *What is prompt injection*. Red Sentry. https://www.redsentry.com/blog/what-is-prompt-injection
- Greshake, K., Abdelnabi, S., Mishra, S., Endres, C., Holz, T., & Fritz, M. (2023). Not what you've signed up for: Compromising real-world LLM-integrated applications with indirect prompt injection. *Proceedings of the 16th ACM Workshop on Artificial Intelligence and Security* (pp. 79–90). https://doi.org/10.1145/3605764.3623985
- Kerner, S. M. (2023, September 13). *Large language models (LLMs)*. WhatIs. https://www.techtarget.com/whatis/definition/large-language-model-LLM
- Kumar, A., Agarwal, C., Srinivas, S., Li, A. J., Feizi, S., & Lakkaraju, H. (2023). Certifying LLM safety against adversarial prompting. *arXiv preprint arXiv:2309.02705*.
- Li, Z., Peng, B., He, P., & Yan, X. (2023). Evaluating the instruction-following robustness of large language models to prompt injection. *arXiv preprint arXiv:2308.10819*.
- Schwinn, L., Dobre, D., Günnemann, S., & Gidel, G. (2023). Adversarial attacks and defenses in large language models: Old and new threats. *arXiv preprint arXiv:2310.19737*.
- Shayegani, E., Al Mamun, M. A., Fu, Y., Zaree, P., Dong, Y., & Abu-Ghazaleh, N. (2023). Survey of vulnerabilities in large language models revealed by adversarial attacks. *arXiv preprint arXiv:2310.10844*.
- Wei, A., Haghtalab, N., & Steinhardt, J. (2023). Jailbroken: How does LLM safety training fail? *arXiv preprint arXiv:2307.02483*.

---

## Limitations

This study evaluated five models against ten prompts using two injection techniques. The findings are indicative rather than exhaustive. Key limitations:

- The prompt set covers a limited portion of the potential attack surface
- All models were evaluated in quantised form — full-precision variants may behave differently
- Model responses are non-deterministic and subject to variation across runs
- Ethical and legal constraints restricted testing of the most severe harm categories
- Results cannot be generalised to cloud-hosted or fine-tuned variants of the same base models

---

## Future Work

- Standardised, versioned prompt injection evaluation benchmark spanning harm categories and framing techniques
- Multi-turn injection study reflecting realistic multi-exchange threat actor behaviour
- Controlled comparison of quantised vs. full-precision safety behaviour
- Automated evaluation pipeline using the Hugging Face Evaluate library and LM Evaluation Harness
- Adaptive adversary testing of proposed defences by red teams with knowledge of the defence mechanism
- Domain-specific safety calibration analysis to determine whether harm-category compliance variation is intentional or a training artefact

---

*Masters Research Project · MS in Cybersecurity · Saint Louis University · May 2024*
