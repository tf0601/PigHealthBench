[README.md](https://github.com/user-attachments/files/36156533/README.md)

# PigHealthBench

**Please cite the following paper if you use PigHealthBench in your research:**

> PigHealthBench: A Benchmark for Evaluating Memory, Reasoning, Multi-Turn Interaction, and Visual Understanding in Multimodal Large Language Models for Pig Diseases
>
> The 41st AAAI Conference on Artificial Intelligence (AAAI-27), 2027.

## Overview

PigHealthBench is a Chinese multimodal dataset and benchmark for pig diseases. It comprises single-turn question-answer (Q&A) pairs, multi-turn dialogues, and images collected in real-world pig farming environments with professionally reviewed captions. We fine-tune seven representative multimodal large language models (MLLMs) and systematically evaluate four capabilities essential for practical applications: domain knowledge memory, professional reasoning, multi-turn interaction, and visual understanding. PigHealthBench provides a unified foundation for the development and evaluation of pig disease MLLMs.
<img width="9684" height="3947" alt="整体流程" src="https://github.com/user-attachments/assets/48ea5374-7df0-4135-a3e2-9c68c12dd6f0" />

**Supplementary Material:** [View PDF](./Appendix.pdf)

## Datasets

### Single-Turn Q&A

- **8,697 Q&A pairs** for domain fine-tuning.
- Based on the Chinese edition of *Diseases of Swine* (11th edition), covering practical domain knowledge such as clinical symptoms, differential diagnosis, treatment, disease prevention, and feeding management.
- Constructed through knowledge cleaning, AI-assisted Q&A generation, and manual review.

### Multi-Turn Dialogues

- **2,734 dialogues** for domain fine-tuning, consisting of 1,146 two-turn, 1,159 three-turn, and 429 four-turn dialogues.
- Organize related domain knowledge into logically coherent dialogues to support multi-turn interaction and professional reasoning.

### Image Captioning

- **12,243 original images** from 3,390 sample groups, collected in real-world pig farming environments across China. Each group corresponds to a distinct pig and contains 1–5 original images.
- Cover common visual abnormalities, including hernias, diarrhea, and skin abnormalities, as well as normal pigs.
- Each original image is accompanied by a manually annotated, expert-reviewed caption describing visible evidence, including the location, severity, and appearance of abnormalities where applicable.
- After data augmentation, the dataset contains **16,950 images**, with five images per sample group. The groups are split into training, validation, and test sets at an 8:1:1 ratio.

| Split | Sample groups | Images |
| :--- | ---: | ---: |
| Training | 2,712 | 13,560 |
| Validation | 339 | 1,695 |
| Test | 339 | 1,695 |
| **Total** | **3,390** | **16,950** |

Original images and their augmented variants are assigned to the same split to prevent augmentation-induced data leakage.

## Benchmark

PigHealthBench evaluates four capabilities through six evaluation datasets in each validation or test split.

| Capability | Evaluation tasks | Samples per split |
| :--- | :--- | :--- |
| **Domain Knowledge Memory** | Single-turn Q&A and multi-turn dialogues | 400 Q&A pairs + 140 dialogues |
| **Professional Reasoning** | Single-turn Q&A and multi-turn dialogues | 400 Q&A pairs + 140 dialogues |
| **Multi-Turn Interaction** | Memory, reasoning, and image-based dialogues | 140 + 140 + 400 dialogues |
| **Visual Understanding** | Image captioning and image-based multi-turn dialogues | 1,695 image-caption pairs + 400 dialogues |

- **Domain Knowledge Memory:** Evaluates the mastery of pig disease knowledge and robustness to semantically equivalent question rephrasing using samples derived from the training data.
- **Professional Reasoning:** Evaluates knowledge synthesis and inference in practical farming scenarios using expert-led, AI-assisted questions and dialogues whose answers require integrating knowledge from multiple training samples rather than direct recall.
- **Multi-Turn Interaction:** Evaluates response accuracy and stability across dialogue turns, using the model's own previous responses as dialogue history.
- **Visual Understanding:** Evaluates the recognition and description of visible abnormalities and the ability to integrate visual evidence with domain knowledge during image-based dialogues.

Multi-turn dialogues are shared across the corresponding benchmarks rather than counted as independent datasets. Evaluation uses BLEU-1, METEOR, ROUGE-1/2/L, BERTScore, and a domain-specific AI-assisted metric assessing knowledge coverage (45 points), hallucination (45 points), and linguistic expression (10 points).

## Ethical Statement

The images were collected through collaborating farms and data contributors without deliberately inducing diseases or performing additional animal interventions for data collection. The public release will exclude sensitive metadata and identifiable personal or farm information. Some images contain wounds, bleeding, lesions, or other potentially sensitive manifestations of pig diseases.

PigHealthBench is intended for research and auxiliary pig health management, not autonomous clinical decision-making. Model responses may be inaccurate, incomplete, or hallucinatory and must not replace qualified veterinarians in diagnosis or treatment. Data release is subject to applicable authorization, privacy, copyright, and licensing requirements.

## Dataset Download

[Download PigHealthBench](https://example.com/pighealthbench) (placeholder; download link coming soon)

## License

The portions of PigHealthBench that the authors are authorized to license will be released under the [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/) license.

The license permits sharing and adaptation for non-commercial purposes, provided that appropriate attribution is given, the license is linked, and any changes are indicated. Commercial use of the licensed material is not permitted under this license. Third-party materials remain subject to their respective rights, licenses, and permissions.
