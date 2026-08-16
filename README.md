# Automated PADER Generation System

## Overview

This project is a prototype AI system designed to automatically ingest raw Individual Case Safety Reports (ICSRs) and output a structured, evidence-grounded Periodic Adverse Drug Experience Report (PADER). 

The core philosophy of this architecture is **Deterministic Math, Generative Prose**. LLMs are explicitly barred from performing arithmetic, deduplication, or data aggregation. All quantitative analysis is processed deterministically via Python (`pandas`), and the AI is used strictly as a formatting and natural language generation engine.

---

## How to Run It (Local / Colab)

This system is designed to run entirely locally using Ollama to ensure zero data leakage of sensitive medical records to third-party APIs.

**1. Install Dependencies:**
bash
sudo apt-get install -y zstd
curl -fsSL [https://ollama.com/install.sh](https://ollama.com/install.sh) | sh
pip install ollama pandas numpy


** 2. Start the Local LLM Server:
Bash
ollama serve &
ollama pull llama3

3. Execute the Pipeline:
Run the provided main.py (or Jupyter Notebook). The script will ingest the dataset, calculate the metrics, ping the local Llama 3 model section-by-section, and output the Final_PADER_Report.md file.

System Architecture
Plaintext
             [Raw CSV Data] 
                   │
                   ▼
┌──────────────────────────────────────────────┐
│ 1. DETERMINISTIC ENGINE (Pandas)             │
│ - Drops duplicate safetyreportids            │
│ - Explodes delimited MedDRA reaction strings │
│ - Aggregates case counts & serious outcomes  │
└──────────────────────┬───────────────────────┘
                       │
               [Fact Store Dict]
                       │
                       ▼
┌──────────────────────────────────────────────┐
│ 2. CONTEXT ORCHESTRATOR                      │
│ - Reads 'pader_config' template              │
│ - Isolates specific facts for each section   │
└──────────────────────┬───────────────────────┘
                       │
              [Scoped Prompt per Section]
                       │
                       ▼
┌──────────────────────────────────────────────┐
│ 3. GENERATION ENGINE (Ollama / Llama 3)      │
│ - Temperature: 0.0 (Strict determinism)      │
│ - Translates facts into regulatory prose     │
└──────────────────────┬───────────────────────┘
                       │
                       ▼
             [Final PADER Markdown]
Design Decisions & "Why"
1. Where AI is Used vs. Deterministic Code

Deterministic (Python): Total case counts, demographic percentages, deduplication, and reaction sorting. If a patient reported three side effects in a single cell, Pandas explodes and deduplicates that string prior to counting.

AI (Llama 3): Exclusively used for synthesizing the Python-calculated dictionaries into readable, neutral regulatory prose.

2. Context Isolation (Anti-Hallucination)
The LLM is never given the full dataset or even the full Fact Store. A configuration dictionary (pader_config) dictates exactly which variables each section is allowed to "see." For example, the LLM writing the "Patient Demographics" section has no access to the adverse reaction counts. This mathematically prevents cross-contamination of facts.

3. Privacy-First LLM Selection
This pipeline utilizes Meta's Llama 3 running locally via Ollama. In a real-world pharmacovigilance environment, pushing unredacted patient CSVs to OpenAI/Anthropic APIs violates data privacy standards. This architecture proves the system can run securely on-premises.

4. Scalability (Version 1 Readiness)
The pipeline is entirely Configuration-Driven. The Python logic does not know what a "PADER" is. To generate a PSUR or DSUR tomorrow, one simply passes a new JSON/Dict schema outlining the new sections and required variables. The underlying Python pipeline and LLM API loops require zero code rewrites.

Evaluation at Scale
Evaluating a single report relies on manual review (the Human-in-the-Loop step). To evaluate 1,000 generated reports, I would implement an automated, deterministic fact-checking layer.

Because the system relies on a Python Fact Store dictionary, the "ground truth" is always known. I would write a validation script that parses the LLM's generated text and asserts that:

Every numerical value in the Fact Store appears correctly in its corresponding Markdown section.

No numbers exist in the output that are not present in the Fact Store (flagging arithmetic hallucinations).

Only reports that pass this strict deterministic check would be passed to the human review queue.

Key Prompts
System Prompt:

"You are an expert regulatory medical writer... DO NOT include meta-talk... ONLY state facts explicitly provided in the analysis results. DO NOT calculate or invent unsupplied percentages or medical conclusions."

User Prompt Template:

"Approved Analysis Results: {section_data} | Task Instructions: {instructions}"

Known Limitations (Version 0)
Expectedness / Labeling: The system does not calculate "expectedness" because a reference CCDS/Product Label was not provided in the dataset.

Static Prompts: Currently, the system uses a universal system prompt for all sections. In Version 1, prompt instructions could be decoupled further, allowing custom system prompts per report type.
