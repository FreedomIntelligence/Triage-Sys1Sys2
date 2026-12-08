# Ask Only When It Matters: System-1 and System-2 Collaboration for Medical Triage

<p align="center">
  Integrating Structured Probabilistic Prediction with
  LLM-based Interactive Information Acquisition
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Task-Medical%20Triage-blue" />
  <img src="https://img.shields.io/badge/Framework-System--1%20%2B%20System--2-green" />
  <img src="https://img.shields.io/badge/Research-LLM%20%2B%20Jev-orange" />
</p>


## 🔍 Overview

This project investigates a collaborative framework for outpatient department-level triage, combining structured probabilistic prediction with LLM-based interactive information acquisition.

The framework integrates **Jev** and large language models (LLMs) to identify appropriate clinical departments from patient consultations. Rather than relying solely on an initial description, it dynamically acquires additional information through multi-turn inquiry and uses a decision-based mechanism to determine whether the final department prediction should be retained or delegated to an independent LLM selector.

## 🧠 Method

### System 1: Structured Probabilistic Prediction

Jev serves as the structured prediction component. Given the publicly available consultation dialogue, historical mapping evidence, and a predefined department list, it produces a probability distribution over 42 second-level clinical departments.

A two-layer mapping mechanism provides additional historical evidence:

- **First-layer mapping:** Retrieves similar historical patient expressions and their corresponding department distributions.
- **Second-layer decision table:** Determines whether to retain Jev's prediction or transfer the final decision to an independent LLM selector.

### System 2: LLM-based Interactive Inquiry

The LLM-based doctor model manages the information acquisition process:

1. Generates an initial question based on the patient's complaint.
2. Evaluates Jev's probability distribution after each patient response.
3. Determines whether additional information is needed.
4. Continues inquiry only when an answerable fact could potentially change the department ranking.
5. Stops inquiry when no further useful question is identified, a repeated question occurs, or the maximum of seven rounds is reached.

After inquiry stops, the second-layer decision table determines the final prediction source. If a transfer is triggered, an independent LLM selector makes its own department prediction based on the same publicly available dialogue and mapping evidence.

## ⚙ Framework

The overall workflow consists of three major stages:

1. **Interactive Information Acquisition:** The doctor model asks questions and the simulated patient responds.
2. **Structured Prediction:** Jev updates its department probability distribution using the accumulated dialogue and historical mapping evidence.
3. **Final Decision:** The transfer decision table determines whether Jev's prediction is retained or an independent LLM selector takes over.

## 📊 Experimental Results

We evaluate the framework on the same 200 consultation cases using two different LLM configurations: GPT and Flash.

| Metric | Jev + GPT | Jev + Flash |
|:---|---:|---:|
| Final Accuracy | **64.50%** | 63.00% |
| Correct Predictions | 129 / 200 | 126 / 200 |
| Average Q&A Rounds | 1.285 | 1.630 |
| Final Predictions by Jev | 157 | 173 |
| Final Predictions by LLM | 43 | 27 |
| Accuracy Using Jev at the Same Stopping Points | 129 / 200 | 125 / 200 |
| Transfer: Corrected / Incorrectly Changed | 1 / 1 | 1 / 0 |

Both configurations share the same department list, first-layer mapping, workflow implementation, and inquiry prompts. The LLM configuration and corresponding second-layer decision table are changed between experiments.

The two configurations generate their own consultation dialogues. Therefore, differences in final performance reflect the combined effects of inquiry, stopping decisions, and final department selection.

## 📂 Repository Structure

The project is organized into the following components:

| Directory | Description |
|:---|:---|
| `code/` | Main workflow, model interfaces, mapping and replay implementation |
| `data/` | Research data, calibration records, and consultation trajectories |
| `build/` | Scripts for reconstructing the two-layer mapping tables |
| `results/` | Experimental results and case-level comparisons |
| `figures/` | Workflow diagrams and visualizations |

Detailed implementation and reproduction instructions will be provided alongside the corresponding project files.

## 🚀 Reproducibility

The project supports offline replay of the archived 200-case experiments without making additional model API calls.

Online inference requires the corresponding Jev and LLM service credentials, together with the required local encoder dependencies.

See the project documentation for environment setup, API configuration, and execution instructions.

## 📚 Data Availability

The research data include consultation records and historical clinical department labels. The redistribution authorization of the original data sources has not yet been verified.

Consequently, raw patient records and derived data artifacts are not released through this public repository pending authorization and privacy review.

## ⚠️ Disclaimer

This project is intended for research purposes only. It is not designed to replace professional medical judgment or serve as an autonomous clinical decision-making system.

## 📖 Citation

Citation information will be added when the associated research paper becomes available.
