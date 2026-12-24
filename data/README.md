# Data sources and setup

Download the input data from the upstream providers and comply with their access, attribution and reuse terms. Original raw inputs are not redistributed with this repository. The local `.gitignore` protects downloaded files.

## BioRED

- Official dataset: [NCBI BioRED](https://github.com/ncbi/BioRED).
- Download: [BIORED.zip](https://ftp.ncbi.nlm.nih.gov/pub/lu/BioRED/BIORED.zip).
- Original publication: Luo et al. (2022), *Briefings in Bioinformatics*, [doi:10.1093/bib/bbac282](https://doi.org/10.1093/bib/bbac282).
- Place the archive as `data/BIORED.zip`, or extract the original BioC JSON files into `data/BioRED/`. Exactly one `Train.BioC.JSON`, `Dev.BioC.JSON` and `Test.BioC.JSON` should be locatable under the data directory.
- When opening the notebook directly in Google Colab, the default fallback location is `/content/BioRED/`; it attempts to download the official archive automatically and offers manual upload on failure. Set `BIORED_DATA_DIR` to an alternative directory if needed.
- Model: [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct); weights download at run time.

Keep raw texts, individual annotations, prompts populated with source texts, and raw LLM responses out of version control.

## Original input fingerprints (SHA-256)

| File | SHA-256 |
|---|---|
| `BioRED/Train.BioC.JSON` | `53e08e0acff5043937cdd3fdb595639e59bfb0390b64760a3840f6e1a2a69987` |
| `BioRED/Dev.BioC.JSON` | `d5ab4d05673ac46fb5e3b2904d2820462dec2c4c50dfcdd8678635ff1b8ce1f5` |
| `BioRED/Test.BioC.JSON` | `35ec8aad0c62032689b4a957220c7532eb067dc7e159d70cc42e6d40e6c447c6` |

These hashes were computed from the original submitted files. Download links were located from the original provider records; files were not re-downloaded during this packaging pass.
