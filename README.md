# LLM ON SNOMED

This project evaluates state-of-the-art Large Language Models (LLMs) for mapping clinical terms to SNOMED CT concepts—both the Fully Specified Name (FSN) and the SNOMED CT Identifier (SCTID). We assess (in)correctness using the ISO/TS 21564 Equivalence Assessment Score (“MapQual”), aiming to understand how well current LLMs can support human coders in semantic mapping.

Performance is tested using the German Corona Consensus Dataset (GECCO), a harmonized dataset used for research in COVID-19 with expert-validated FSN and SCTID. We use a representative subset of GECCO that serves as a benchmark for this project. The FSN and SCTID of the benchmark and of all models are evaluated using MapQual.

## Project Organization

```
├── README.md           <- Top-level README for developers using this project
├── LICENSE             <- MIT License
├── Data/               <- Model outputs with the respective MapQual scoring
├── Figures/            <- Created when running llm_on_snomed.ipynb
├── Tables/             <- Created when running llm_on_snomed.ipynb
├── LLM_Data.xlsx       <- Benchmark dataset with the respective MapQual scoring
├── llm_on_snomed.ipynb <- Notebook for data loading, cleaning & all analysis
└── environment.yml     <- conda env requirements
```


## Installation

1) Clone
```bash
git clone https://github.com/BIH-CEI/llm-snomed-mapping.git
cd llm-snomed-mapping
```

2) Create the environment
```bash
conda env create -f environment.yml
```

3) Activate it
```bash
conda activate llm_on_snomed-env
```

4) Run the analysis
```bash
jupyter lab llm_on_snomed.ipynb
```


## License

This project is licensed under the MIT License – see [LICENSE](LICENSE).
