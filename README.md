Applied AI Security & Evaluation — Technical Project Portfolio

Author: Rudra Jadhav
This repository serves as a consolidated technical index of two independent software and evaluation engineering projects focused on LLM adversarial defense and reproducible failure-mode indexing.

1. Aegis AI — Two-Model Behavioral Jailbreak Defense Sandbox

• Source Code & Architecture Docs: https://github.com/pasterpo/Aegis-AI
• Live Client-Side Testing Sandbox: https://pasterpo.github.io/Aegis-AI/

Technical Overview

Static prompt classifiers inspect guessed user intent on raw text and routinely miss obfuscated, encoded, or multi-turn jailbreaks, while exposing a judge LLM directly to raw prompts introduces second-order (transitive) prompt injection risks.
Aegis AI implements a two-stage behavioral sandbox:
1. Sacrificial Honeypot (Model 1): Processes the raw untrusted prompt in isolation so hidden adversarial payloads manifest behaviorally in the output.
2. Prompt-Isolated Evaluator (Model 2): Evaluates only Model 1's output (never the raw prompt), classifying behavior into normal, attempted, or jailbroken with a fail-closed fallback, strike tracking, and client-side prompt-echo checks before forwarding benign requests.
(Full Mermaid pipeline diagram, side-by-side ROT13 execution traces, and client-side OpenRouter code are documented in the repository link above.)

2. ENAIH — Encyclopedia of AI Hallucinations

• Live Database Platform: https://enaih.org/
• Curated Prompt-Response Dataset Repo: https://github.com/pasterpo/AI-Hallucination-Prompts

Technical Overview

Co-founded an open, community-maintained database (modeled on OEIS-style A0000XX indexing) for documenting, categorizing, and verifying reproducible hallucinations and reasoning failures across frontier LLMs and generative AI search systems.
• Taxonomy & Verification: Indexes 60+ reviewed entries across 10 failure categories (Fake Code/API, Tokenization, Math/Arithmetic, Temporal Confusion, Instruction-Following Failures, Fabricated Citations, and Spiraling/Looping) with multi-run reproducibility scores.
• Production Search Failure Analysis: Includes empirical investigation of entity-disambiguation collisions in production generative AI search (featured in Search Engine Roundtable, Nov 18, 2026).
