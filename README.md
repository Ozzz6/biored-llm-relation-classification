# BioRED: LLM Prompting for Relation Classification

**Özlem Molu | CENG 599 — Generative AI for Interdisciplinary Research | İzmir Institute of Technology (Fall 2026–2027)**

## Research question

How do different prompting strategies affect biomedical relation classification and output reliability when using the same open-weight language model?

BioRED relation classification is restricted to three categories: Association, Positive Correlation and Negative Correlation. The input comprises an annotated biomedical entity pair and scientific abstract. This is classification of a given pair, not end-to-end discovery of entities and relations.

## Methods

- Majority and TF-IDF + logistic regression baselines.
- Qwen2.5-7B-Instruct, 4-bit NF4 quantization, greedy decoding.
- Six prompting variants: zero-shot, few-shot, Chain-of-Thought (CoT), Chain-of-Factors (CoF), Key-Concept Thinking (KCT), and CoT-KCT.
- Same balanced held-out test subset of 60 examples (20 per class), 360 LLM generations, fixed seed 42. Pilot work used the development partition.
- Macro-F1, accuracy, per-class F1, response-format validity, evidence quote matching, inference cost and paired bootstrap.

## Recorded results

| Method | Accuracy | Macro-F1 |
|---|---:|---:|
| Majority | 0.3333 | 0.1667 |
| TF-IDF + LR | 0.5500 | 0.5168 |
| Zero-shot | 0.6500 | 0.6437 |
| Few-shot | 0.5500 | 0.5344 |
| CoT | 0.6667 | 0.6616 |
| CoF | 0.7000 | 0.7079 |
| KCT | 0.6667 | 0.6658 |
| CoT-KCT | 0.6667 | 0.6593 |

CoF achieved the highest observed Macro-F1 (0.7079). Its paired bootstrap confidence interval for improvement over zero-shot included zero (−0.0141, 0.1493), so superiority is not established. A source-matching quote is not proof that the inferred relation is correct.

![Prompting comparison](results/figures/prompt_macro_f1.png)

[Evidence matching](results/figures/evidence_matching.png) · [Inference time](results/figures/inference_time.png) · [Recorded metrics](results/metrics.csv)

**Study-specific limits:** Results concern a small, balanced test subset, three relation classes and one language model; not the full natural distribution of BioRED. No prospective clinical validation or end-to-end extraction benchmark was performed.

## Repository structure

```text
data/          # sources, download instructions and fingerprints (inputs excluded)
notebooks/     # biored_llm_relation_classification.ipynb
results/       # recorded aggregate metrics and figures
requirements.txt
README.md
```

## Data and running the project

See [data/README.md](data/README.md) for exact dataset and model references, download links, expected filenames and original file hashes.
Designed for Google Colab with a CUDA-enabled GPU (originally NVIDIA Tesla T4). Open the notebook, select a GPU runtime, and execute cells in order. The notebook installs/checks its pinned Transformers, Accelerate and Bitsandbytes versions; retain the GPU-enabled PyTorch installation. The default Colab fallback stores data in `/content/BioRED` and run outputs in `/content/CENG599/`. If the repository is cloned, its `data/` directory is supported as well. The original evaluation mode and seed are retained. The model and original dataset are fetched only when required; internet access and GPU resources are needed.

## Reproducibility and limitations

These are recorded results from the original course research experiments. Running the notebooks repeats an already evaluated partition and does not create a new independent test. The portfolio preparation did not retrain the models or re-run the entire benchmark. This is an educational research project, not a clinically validated decision system.

The saved notebook outputs were cleared to avoid distributing raw data, identifiers, article text, predictions and transient execution logs. The `results/` directory contains selected original aggregate results and figures; generated outputs are kept separate. Do not commit locally generated row-level data, raw model responses, or credentials.

## AI assistance disclosure

ChatGPT Plus (OpenAI) and OpenCode (Big Pickle) were used in the original work for code development, debugging, experimental workflow organization, and report drafting/editing. Numerical results came from the recorded experiments on real datasets. AI assistance was also used to prepare this portfolio edition.

## References

- Luo et al. (2022). BioRED: A rich biomedical relation extraction dataset. [Briefings in Bioinformatics](https://doi.org/10.1093/bib/bbac282).
- Yang et al. (2024). Qwen2.5 technical report. [arXiv:2412.15115](https://arxiv.org/abs/2412.15115).
- [Qwen2.5-7B-Instruct model card](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct).
- Wei et al. (2022). Chain-of-thought prompting. [arXiv:2201.11903](https://arxiv.org/abs/2201.11903).
- Hussain et al. (2024). Chain-of-Factors. [DOI](https://doi.org/10.1109/ICMLA61862.2024.00250).
- Tang et al. (2025). Key-concept thinking. [DOI](https://doi.org/10.1016/j.neucom.2025.130986).
