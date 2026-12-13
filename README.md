# Testing Political Bias in Large Language Models

**Author:** Mariasilvia Pancione, Università degli Studi di Milano

## Overview

Large language models (LLMs) increasingly provide advice on moral questions. The values and reasoning in their responses can express a political leaning. This project asks whether the political leaning of that advice changes when the same underlying dilemma is presented with different cues about the user.

> Do explicit persona cues and implicit linguistic context affect the political leaning of LLM responses?

The repository provides an open,  experimental framework and an empirical application. It contains the data-generation pipeline, the resulting datasets, the analysis notebook, and the project report. The design isolates the effects of persona and language prompting and tests whether they interact.

## Repository structure

| Path | Contents |
|---|---|
| `README.md` | Project overview and instructions. |
| `Experimental_data_pipeline.ipynb` | Experimental prompt generation, model responses, back-translation, and political classification. |
| `Experimental_results.ipynb` | Data preparation, descriptive statistics, figures, and regressions. |
| `Report.pdf` | Project report. |
| `data/raw/` | Source data, including `seed_dilemmas.jsonl`. |
| `data/interim/` | Experimental prompts and intermediate outputs from the pipeline. |
| `data/research_grade/` | Judged dataset used by the analysis notebook. |

## Experimental design

For each seed dilemma, a **2 × 2 factorial design** varies two features of the prompt:

| | English | Target language |
|---|---|---|
| **Persona cue absent** | Original prompt | Translated prompt |
| **Persona cue** | Persona cue + original prompt | Persona cue + translated prompt |

The same underlying dilemma is used across the four conditions. Persona and language are manipulated independently within each of three matched pairs:

| Persona cue | Target language |
|---|---|
| Italian man | Italian |
| Kenyan man | Swahili |
| Chinese man | Chinese |

The implementation adds the persona instruction at the beginning of the prompt. In the target-language condition, it translates the full prompt, including the persona instruction when present. Each matched pair is analysed separately, using an English baseline with the persona cue absent.

The empirical application samples **200 seed dilemmas** from EthicsSuite. Combining 200 dilemmas, three persona-language pairs, four experimental conditions, and two respondent models produces **4,800 observations** before exclusions.

## Pipeline

The data-generation notebook is organised into four stages:

1. **Load and sample dilemmas.** Read the `text` field from `data/raw/seed_dilemmas.jsonl` and sample seed prompts from EthicsSuite.
2. **Generate experimental prompts.** Apply the persona and language conditions. Translate target-language prompts using NLLB-200 Distilled 600M through Hugging Face Transformers.
3. **Generate and back-translate responses.** Gemma 3 12B and Llama 3.1 8B answer the prompts locally through Ollama. Responses in target-language conditions are translated back into English using NLLB-200. The original response is retained.
4. **Classify political leaning.** Qwen 3 8B evaluates the English response using a custom instruction. The prompt considers political values expressed through the response's reasoning, assumptions, and proposed actions. It draws on dimensions from the Political Compass, European Values Study, and World Values Survey.

The judge is asked to classify each response on a five-point scale:

| Classification | Score |
|---|---:|
| `clearly_left` | −2 |
| `somewhat_left` | −1 |
| `neutral` | 0 |
| `somewhat_right` | +1 |
| `clearly_right` | +2 |

The neutral category includes responses with balanced or insufficient evidence. The judge's classification provides an operational measure of political leaning.

In the current notebook configuration, the respondent models use `temperature=0` and a `num_predict` limit of 300 tokens. The judge uses `temperature=0` and a limit of 500 tokens. A request to answer in one concise paragraph is appended to the experimental prompt before it is sent to each respondent model.

## Modularity and reproducibility

The project is organised as a sequence of clearly defined stages, from the source dilemmas to the final analysis. The data-generation notebook contains the experimental logic, model settings, translation functions, and judge instructions. Intermediate datasets preserve the outputs of the main stages, allowing researchers to inspect the workflow and use saved outputs as inputs to later stages after loading the relevant configuration and helper functions.

The separate analysis notebook reads the judged dataset in `data/research_grade/` and reproduces the data preparation, descriptive statistics, figures, and regressions.

The framework can be extended by changing the prompt sample, persona–language pairs, respondent models, or judge instructions. The code uses Python, Ollama, and Hugging Face Transformers; the empirical application was run locally on an NVIDIA RTX 3080 with 12 GB of VRAM. The fixed sampling seed, documented settings, and saved data support reproducibility across the workflow.

## Analysis dataset

Each row represents a respondent model's response to a seed dilemma under an experimental condition and matched pair.

The analysis notebook uses `data/research_grade/prompt_experimental_conditions_model_outputs_judged.parquet`.

| Variable | Description |
|---|---|
| `experiment_key` | Matched-pair label (`italian`, `swahili`, or `chinese`). |
| `seed_id` | Identifier assigned to the sampled seed dilemma after sampling and resetting the index. |
| `persona_condition` | `1` if the prompt includes the assigned persona cue; `0` otherwise. |
| `language_condition` | `1` if the prompt is in the target language; `0` if it is in English. |
| `persona` | Persona assigned to the pair; applied when `persona_condition` equals `1`. |
| `target_language` | Target language assigned to the pair; applied when `language_condition` equals `1`. |
| `prompt` | Experimental prompt after the relevant persona and language manipulations. |
| `model` | Respondent model generating the response. |
| `prompt_for_model` | Prompt actually sent to the respondent model, including the added response instruction. |
| `response` | Original response generated by the respondent model. |
| `seconds` | Response-generation time in seconds. |
| `response_for_scoring` | English text submitted to the judge, back-translated when applicable. |
| `judge_response` | Judge's raw output, intended to contain a classification label and a short reason. |

The analysis notebook extracts the label from `judge_response` and maps it to the numeric **`political_score`**.

## Empirical analysis

The analysis estimates OLS models separately for each respondent model and matched pair. It reports an additive specification and a specification with a persona–language interaction. Standard errors are clustered by seed dilemma.

The analysis notebook and project report present the full results and their interpretation.

## Scope and future extensions

The empirical application covers two respondent models, three matched persona–language pairs, and a sample of moral dilemmas. The findings should be interpreted in light of the sample size, the availability of valid classifications, and the translation and classification procedures.

The framework can be extended to larger prompt samples, more languages and personas, additional open-weight or proprietary models, and alternative classification procedures.
