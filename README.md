# Applied AI Security & Evaluation

### Technical Project Portfolio

**Author:** [Rudra Jadhav](https://rudrajadhav.me/)

This repository is a consolidated index of work in LLM safety, adversarial evaluation, hallucination research, and reproducible AI failure analysis.

| Project | Focus | Links |
| --- | --- | --- |
| **Aegis AI** | Behavioral jailbreak defense and prompt-injection mitigation | [Source & documentation](https://github.com/pasterpo/Aegis-AI) · [Live demo](https://pasterpo.github.io/Aegis-AI/) |
| **ENAIH** | Reproducible cataloging and verification of AI hallucinations | [Live platform](https://enaih.org/) · [Prompt-response dataset](https://github.com/pasterpo/AI-Hallucination-Prompts) |

---

## Aegis AI

**Two-model behavioral sandbox for testing jailbreak defenses**

Aegis AI explores whether observable model behavior can be used as a defense signal instead of relying only on static prompt classification.

The system uses a two-stage architecture:

1. **Honeypot model** — Processes the raw, untrusted prompt while its hidden behavior is observed.
2. **Isolated evaluator** — Receives the honeypot output rather than the original prompt and classifies it as `normal`, `attempted`, or `jailbroken`.

The evaluator can fail closed, and the interface tracks session strikes and checks whether attempted jailbreak responses contain unsafe prompt echoes before forwarding a benign response.

**Key areas**

- LLM jailbreak defense
- Behavioral rather than lexical adversarial detection
- Second-order prompt-injection risk reduction
- Model-evaluator separation
- Fail-closed fallback behavior
- Interactive red-team testing

- [Explore the source and architecture](https://github.com/pasterpo/Aegis-AI)
- [Open the live testing sandbox](https://pasterpo.github.io/Aegis-AI/)

---

## ENAIH

**Encyclopedia of AI Hallucinations**

ENAIH is an open, community-maintained database for documenting and verifying reproducible hallucinations and reasoning failures across frontier language models and AI search systems.

The project uses structured OEIS-inspired identifiers and captures the prompt, model response, failure category, verification status, and reproducibility evidence. This makes individual failures easier to reproduce, compare, and evaluate instead of treating them as isolated anecdotes.

**Key areas**

- Failure taxonomy and reproducibility scoring
- Prompt-response dataset curation
- Fabricated citations and code/API claims
- Arithmetic, tokenization, and temporal errors
- Instruction-following failures
- Production generative-search failure analysis
- Community-driven verification

- [Visit ENAIH](https://enaih.org/)
- [Browse the prompt-response dataset](https://github.com/pasterpo/AI-Hallucination-Prompts)

---

## Portfolio Themes

- **Applied AI security:** Designing practical defenses against jailbreaks and indirect prompt injection.
- **Red teaming:** Turning adversarial prompts into repeatable evaluation cases.
- **AI evaluation:** Measuring model failure modes across prompts, runs, and response patterns.
- **Data curation:** Preserving exact prompts and responses for transparent analysis.
- **Security engineering:** Building systems with isolation, fail-closed behavior, and explicit threat models.
