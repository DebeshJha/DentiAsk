# DentiAsk: A VQA Benchmark for Multimodal Reasoning in Panoramic Dental Radiographs

[![Dataset](https://img.shields.io/badge/Dataset-OSF-blue)](https://osf.io/sd7fk/overview)
[![Code](https://img.shields.io/badge/Code-GitHub-black)](https://github.com/DebeshJha/DentiAsk)
[![Task](https://img.shields.io/badge/Task-Dental%20VQA-green)](#)
[![Modality](https://img.shields.io/badge/Modality-Panoramic%20Dental%20X--ray-orange)](#)

## Overview

**DentiAsk** is a clinician-validated visual question answering (VQA) benchmark for multimodal reasoning in panoramic dental radiographs. The dataset pairs high-resolution panoramic dental X-rays with expert-curated diagnostic question-answer annotations covering three clinically important dental conditions: **periapical radiolucency (PARL)**, **impacted teeth**, and **dental caries**.

Unlike conventional dental imaging datasets that primarily support segmentation or classification, DentiAsk evaluates whether vision-language models can perform clinically meaningful diagnostic reasoning. The benchmark supports multiple reasoning dimensions, including disease recognition, subtype classification, anatomical localization, and numerical quantification.

## Key Features

- **1,000** high-resolution panoramic dental radiographs
- **10,000** expert-curated question-answer pairs
- Three clinically relevant dental conditions:
  - Periapical radiolucency (PARL)
  - Impacted teeth
  - Dental caries
- Multiple diagnostic reasoning tasks:
  - Binary disease recognition
  - Subtype classification
  - Anatomical localization
  - Numerical counting
- Benchmarking of state-of-the-art vision-language models
- Designed to evaluate the gap between visual recognition and clinically grounded reasoning

## Dataset Access

The DentiAsk dataset is freely available through OSF:

**Dataset:** https://osf.io/sd7fk/overview

Benchmarking code, usage instructions, and updates are maintained in the official GitHub repository:

**GitHub:** https://github.com/DebeshJha/DentiAsk

## Dataset Structure

Each panoramic dental radiograph is associated with structured diagnostic questions covering PARL, impacted teeth, and dental caries. The question-answer pairs are designed to evaluate multiple levels of clinical reasoning.

Example question types include:

| Task Type | Example Question | Example Answer Format |
|---|---|---|
| Binary recognition | Is there any sign of PARL? | Yes / No |
| Localization | Where is the PARL located? | Upper-Left, Lower-Center, etc. |
| Subtype classification | Are the teeth partially impacted, fully impacted, or both? | Fully Impacted / Partially Impacted / Both / N/A |
| Numerical counting | How many teeth have caries? | Integer count |

## Anatomical Localization Scheme

DentiAsk uses a six-region anatomical localization framework for panoramic dental radiographs:

- Upper-Left
- Upper-Center
- Upper-Right
- Lower-Left
- Lower-Center
- Lower-Right

This region-based design provides clinically interpretable spatial supervision while reducing ambiguity caused by missing teeth, incomplete dentition, developmental variation, or partial visibility.

## Benchmark Tasks

DentiAsk is designed to evaluate whether multimodal models can move beyond image-level recognition and perform query-conditioned diagnostic reasoning. The benchmark includes:

1. **Disease recognition:** determine whether a condition is present.
2. **Subtype classification:** identify clinically meaningful subtypes, such as partially or fully impacted teeth.
3. **Spatial localization:** identify the anatomical region where a condition is located.
4. **Numerical quantification:** count the number of affected teeth.

## Baseline Models

The paper benchmarks multiple state-of-the-art vision-language models, including:

- LLaVA-v1.5
- LLaVA-v1.6
- LLaVA-Med
- Qwen-VL-Chat
- InternVL2

These experiments reveal that current models perform reasonably well on recognition-oriented questions but struggle with localization, counting, and multi-step diagnostic reasoning.

## Recommended Evaluation Metrics

For structured dental VQA, we recommend reporting task-specific metrics in addition to text-generation metrics:

| Task | Recommended Metrics |
|---|---|
| Yes/No recognition | Accuracy, F1-score, sensitivity, specificity |
| Subtype classification | Accuracy, macro-F1 |
| Localization | Exact match, region-level F1, Jaccard similarity |
| Counting | Accuracy, mean absolute error, RMSE |
| Generated answers | ROUGE, METEOR |

## Citation

If you use DentiAsk in your research, please cite the paper:

```bibtex
@article{jha2026dentiask,
  title={DentiAsk: A VQA Benchmark for Multimodal Reasoning in Panoramic Dental Radiographs},
  author={Jha, Debesh and Dutta, Tapas Kumar and Paudel, Roshan and Susladkar, Onkar Kishor and Ghimire, Aashish and Dhakal, Anupam and Adhikari, Sabin and Yadav, Nand Kumar and Nayak, Deepak Ranjan and Pawar, Pravin and Chen, William C. W. and Reynolds, Glenda},
  journal={arXiv preprint},
  year={2026}
}
```

## License

Please refer to the OSF dataset page and repository license for terms of use. Users are responsible for complying with all applicable ethical, institutional, and data-use requirements.

## Contact

For questions, please contact:

**Debesh Jha**  
Biomedical Perception & Intelligence Lab  
University of South Dakota  
Email: debesh.jha@usd.edu
