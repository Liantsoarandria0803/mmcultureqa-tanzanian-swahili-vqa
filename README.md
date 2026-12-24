# Tanzanian Swahili Visual Question Answering

**SemEval-2027 MMCultureQA · Tasks 1 and 2**  
**Team:** `liantsoa`  
**Author:** Liantsoa Rantoniaina Randrianasimbolarivelo  
**Affiliation:** African Institute for Mathematical Sciences (AIMS)  
**Language:** Tanzanian Swahili (Kiswahili, `sw`)

This repository documents my experiments on culturally grounded visual question answering in Tanzanian Swahili. We study two input settings: spoken questions paired with images (Task 1) and written questions paired with images (Task 2). The project explores a progression from end-to-end omni-modal models to task-specialized vision-language systems and a modular automatic-speech-recognition/vision-language-model (ASR–VLM) cascade.

> **Status:** Research project and system description for SemEval-2027 MMCultureQA. The scores below are the author-reported EvalAI results supplied for the evaluated system variants; they are not independently recomputed in this repository because the blind test references are unavailable.

## Project overview

### Task 1 — Spoken Visual QA

Input: an RGB image and a spoken question in Tanzanian Swahili. Output: a written answer in Swahili.

We investigated:

1. Qwen2.5-Omni-3B zero-shot inference.
2. Qwen2.5-Omni-3B fine-tuning with QLoRA.
3. A modular pipeline using a Swahili-adapted Whisper ASR model to transcribe the question, followed by Qwen3-VL-4B-Instruct with the `qwenswahii` adapter to reason over the transcript and image.

The ASR model used in the cascade is [`openchs/whisper-helpline-sw-v1`](https://huggingface.co/openchs/asr-whisper-helpline-sw-v1), a Whisper-based model fine-tuned for Swahili speech. The local development WER reported in the paper is 2.9%.

### Task 2 — Textual Visual QA

Input: an RGB image and a written question in Tanzanian Swahili. Output: a written answer in Swahili.

We investigated Qwen2.5-Omni-3B, Qwen3-VL-2B, and Qwen3-VL-4B. The experiments compare language-model-only LoRA with configurations that also adapt visual projection/merger components, as well as different training subsets and inference-time decoding settings.

## Official EvalAI results

The following table summarizes the EvalAI scores provided for the blind evaluation. All listed variants have **100% prediction coverage**. Scores are shown as reported; they should not be confused with local development-set results.

### Task 1 — Spoken VQA

| System | BERTScore-F1 | Precision | Recall | BLEU | ROUGE-L | Coverage |
|---|---:|---:|---:|---:|---:|---:|
| Qwen2.5-Omni zero-shot | 0.482897 | 0.443222 | 0.534582 | 0.0972 | 0.023752 | 1.00 |
| Qwen2.5-Omni fine-tuned | 0.630215 | 0.631807 | 0.631695 | 8.2474 | 0.179973 | 1.00 |
| Whisper + Qwen3-VL-4B cascade | **0.709710** | **0.718373** | **0.704015** | **19.6274** | **0.358361** | 1.00 |

### Task 2 — Textual VQA

| System | BERTScore-F1 | Precision | Recall | BLEU | ROUGE-L | Coverage |
|---|---:|---:|---:|---:|---:|---:|
| Qwen2.5-Omni fine-tuned | 0.437190 | 0.369060 | 0.551233 | 0.1322 | 0.0094 | 1.00 |
| Qwen3-VL-2B, LLM-only | 0.652846 | 0.657182 | 0.650841 | 11.7059 | 0.220705 | 1.00 |
| Qwen3-VL-4B, 4,000 training examples | 0.692329 | 0.693600 | 0.693547 | 18.8662 | 0.308269 | 1.00 |
| Qwen3-VL-4B, 7,889 training examples | **0.721840** | **0.729452** | **0.716807** | **21.9050** | **0.379892** | 1.00 |

**Important distinction:** the Task 2 scores of 0.692329 and 0.721840 belong to two different Qwen3-VL-4B runs (4,000 and 7,889 training examples, respectively). They are not scores from the same checkpoint. The experiments also differ in dataset-revision handling, so the difference should not be interpreted as a controlled estimate of the effect of training-set size alone.

## Local development results

Local development experiments are reported separately from EvalAI:

- **Task 1:** the Whisper–Qwen3-VL cascade reached 0.7399 BERTScore-F1 on the matched Dev-200 subset, compared with 0.6391 for Omni QLoRA. A gold-transcript Oracle reached 0.7551.
- **Task 2:** Qwen3-VL-2B LLM-only reached 0.6640 on Dev-200. The Qwen3-VL-4B run trained on 4,000 examples reached 0.6779, while a separate 7,889-example run reached 0.7401. Inference-only tuning reached 0.7293 on a separate Fresh Dev-200 subset.

These numbers use local development subsets and are **not directly interchangeable** with the blind EvalAI scores.

## Experiment notebooks

All ten experiment notebooks are hosted on Kaggle. The links below point to the runnable notebooks and their associated outputs.

### Task 1 — Spoken VQA

| # | Experiment | Description | Notebook |
|---:|---|---|---|
| 1 | Qwen2.5-Omni zero-shot | Initial end-to-end audio-visual baseline without task fine-tuning. | [Open notebook](https://www.kaggle.com/code/liantsoarandria/sqatest) |
| 2 | Qwen2.5-Omni QLoRA | Fine-tunes the Omni model for spoken visual QA using QLoRA. The configured ASR auxiliary flag did not add ASR examples because the loaded data had no question-transcript field. | [Open notebook](https://www.kaggle.com/code/liantsoarandria/loraqwenomnisqa/notebook?scriptVersionId=383462469) |
| 3 | Whisper–Qwen3-VL cascade | Modular pipeline: Swahili speech transcription with the adapted Whisper model, followed by image-question reasoning with Qwen3-VL-4B. | [Open notebook](https://www.kaggle.com/code/liantsoarandria/cascade) |

### Task 2 — Textual VQA

| # | Experiment | Description | Notebook |
|---:|---|---|---|
| 4 | Qwen2.5-Omni end-to-end QLoRA | Fine-tunes the Omni model for image plus written-question input. | [Open notebook](https://www.kaggle.com/code/liantsoarandria/notebook2d3cd656e2) |
| 5 | Omni vision-projector experiment | Tests LoRA together with visual patch-merger/projector adaptation. | [Open notebook](https://www.kaggle.com/code/liantsoarandria/visionprojector-lora-experiments#Devtest-submission) |
| 6 | Qwen3-VL-2B LLM-only | Fine-tunes the language-model component while keeping the visual projection path fixed. | [Open notebook](https://www.kaggle.com/code/liantsoarandria/basev1llmfinetunningonly) |
| 7 | Qwen3-VL-2B LLM + projector | Compares language-model LoRA with additional visual projector/merger adaptation. | [Open notebook](https://www.kaggle.com/code/liantsoarandria/q2experiments-projector-llm-finetunning) |
| 8 | Qwen3-VL-4B, 4,000 examples | Corrected 4,000-example LLM-only LoRA run; completed 500/500 optimizer steps and selected checkpoint step 500. | [Open notebook](https://www.kaggle.com/code/liantsoarandria/experiments-with-qwen3-vl-4b?scriptVersionId=380430495) |
| 9 | Qwen3-VL-4B, full training set | Separate Qwen3-VL-4B LLM-only run using 7,889 training examples; best checkpoint at step 900. | [Open notebook](https://www.kaggle.com/code/liantsoarandria/qwen3vlalltrainningsets) |
| 10 | Inference-only tuning | Compares prompt length, generation length, and repetition penalty using the trained `qwenswahii` adapter without further training. | [Open notebook](https://www.kaggle.com/code/liantsoarandria/inferencemmcultureqafinal) |

## Paper

The paper and its LaTeX source are included in [`paper/`](paper/):

- [Read the paper (PDF)](paper/main.pdf)
- [LaTeX source](paper/main.tex)
- [Figures](paper/figures/)

The source is designed for **pdfLaTeX**. To compile locally from the `paper/` directory:

```bash
pdflatex main.tex
pdflatex main.tex
```

The second compilation resolves cross-references and links.

## Reproducibility notes

- Dataset: [`QCRI/MMCQA-SemEval27`](https://huggingface.co/datasets/QCRI/MMCQA-SemEval27)
- Task 1 configuration: `sqa_tanzania_sw`
- Task 2 configuration: `qa_tanzania_sw`
- Primary local development subset: 200 examples, seed 42
- Validation subset: 100 examples, seed 43
- Fresh inference-tuning subset: 200 examples, seed 314159
- Main VLM: `Qwen/Qwen3-VL-4B-Instruct`
- Swahili ASR: [`openchs/asr-whisper-helpline-sw-v1`](https://huggingface.co/openchs/asr-whisper-helpline-sw-v1)
- Adapted VLM: `liantsoarandria/qwenswahii`
- Main compute environment: one NVIDIA Tesla T4 GPU with approximately 16 GiB of memory

The full training data and evaluation references are not redistributed in this repository. Please obtain the dataset from its official source and follow its access and usage terms. The Kaggle notebooks contain the experiment-specific code, configurations, and logs.

## Limitations

All fine-tuning experiments use a single seed, so confidence intervals and statistical significance estimates are unavailable. The work was constrained by the project timeline and access to a single 16-GiB Tesla T4 GPU; the Qwen3-VL-4B 4,000-example run alone required about 161.5 minutes for 500 optimizer steps. These constraints limited repeated-seed runs, exhaustive hyperparameter searches, and broader matched comparisons. The evaluation covers Tanzanian Swahili only. The ASR–VLM cascade adds sequential inference latency and may propagate transcription errors into visual reasoning. Some runs use different dataset revisions or evaluation subsets, so only explicitly matched comparisons should be interpreted as controlled comparisons. Official EvalAI results are reported from the author's leaderboard outputs and cannot be recomputed locally because the blind references are unavailable.

## Repository structure

```text
.
├── README.md
└── paper/
    ├── main.pdf
    ├── main.tex
    └── figures/
        ├── fig1_task1_spoken_vqa.png
        ├── fig2_task2_textual_vqa.png
        ├── fig3_task2_inference_ablation.png
        └── fig4_cross_task_synthesis.png
```

## Contact

For questions about the experiments or the paper, please open a GitHub issue or contact the author through the links on the [personal portfolio](https://liantsoax08randria.netlify.app).
