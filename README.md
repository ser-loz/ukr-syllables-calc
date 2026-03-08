# Unique Syllables in the Ukrainian Language

A computational linguistics project that calculates the number of **unique syllables** in the Ukrainian language using a verified scientific methodology.

## Objective

Determine the complete set of unique syllables that occur in Ukrainian by:

1. Processing the most comprehensive, scientifically maintained Ukrainian morphological dictionary
2. Applying syllabification rules derived from the latest officially approved orthography standard

## Data Sources

### Dictionary — ВЕСУМ (Великий електронний словник української мови)

- **Full name**: Великий електронний словник української мови (Large Electronic Dictionary of Ukrainian)
- **Authors**: Андрій Рисін, Василь Старко, команда БрУК
- **Repository**: <https://github.com/brown-uk/dict_uk>
- **Web version**: <https://vesum.nlp.net.ua/>
- **License**: CC BY-NC-SA 4.0
- **Why this source**: ВЕСУМ is the most comprehensive, actively maintained, and scientifically rigorous Ukrainian morphological dictionary. It is used in LanguageTool, LibreOffice, Firefox, and numerous NLP projects. The project generates all valid word forms from base lemmas using morphological affix rules.

We use `dict_corp_vis.txt.bz2` from the [v6.7.5 release](https://github.com/brown-uk/dict_uk/releases/tag/v6.7.5) — the full expanded morphological dictionary containing ~3.96M unique word forms with POS tags, filtering out forms tagged as `:bad`, `:obsc`, or `:vulg`.

### Syllabification Rules — Український правопис (2019)

- **Full name**: Український правопис (Ukrainian Orthography)
- **Edition**: 2019 (latest)
- **Approved by**: Cabinet of Ministers of Ukraine, Resolution No. 437, 22 May 2019
- **Authority**: National Academy of Sciences of Ukraine, Institute of the Ukrainian Language
- **Supplementary sources**: Standard Ukrainian phonology references (Тоцька Н. І., 1981; Жовтобрюх М. А. et al., 1979)

The syllabification algorithm implements the **principle of rising sonority** (принцип висхідної звучності) with the standard three-tier consonant classification: vowels, sonants (сонорні), and obstruents (шумні).

## Setup

### Prerequisites

- [Conda](https://docs.conda.io/en/latest/) (Miniconda or Anaconda)
- Git

### Create Environment and Jupyter Kernel

```bash
# Create the conda environment
conda env create -f environment.yml

# Activate it
conda activate ukr-syllables

# Register as a Jupyter kernel
python -m ipykernel install --user --name ukr-syllables --display-name "Python (ukr-syllables)"
```

### Run

Open `syllables_calc.ipynb` in VS Code (or JupyterLab) and select the **"Python (ukr-syllables)"** kernel.

## Project Structure

```
ukr-syllables-calc/
├── syllables_calc.ipynb   # Main analysis notebook
├── environment.yml        # Conda environment specification
├── README.md              # This file
├── LICENSE                # MIT (code) + CC BY-NC-SA 4.0 notice (derived data)
├── .gitignore
└── data/                  # Downloaded dictionary data (gitignored)
```

## Methodology

1. **Download** the ВЕСУМ `dict_corp_vis.txt.bz2` release (all expanded word forms with POS tags)
2. **Clean** the data: lowercase, filter to Ukrainian-alphabet-only entries, split compound words
3. **Syllabify** every word form using the phonological rules from Український правопис (2019)
4. **Collect** all unique syllables across the entire dictionary
5. **Analyse** the results: frequency distributions, syllable structure patterns

## Key Results

| Metric | Value |
|--------|-------|
| Dictionary version | ВЕСУМ v6.7.5 |
| Total word forms processed | ~6.67M |
| Unique word-parts (after splitting compounds) | ~3.68M |
| **Unique syllables found** | **24,318** |
| Most frequent syllable | «ва» (466,529 occurrences) |
| Most common syllable pattern | CCVS |

> Full analysis with charts and frequency distributions is in the notebook.

## References

- Рисін А., Старко В. *Великий електронний словник української мови (ВЕСУМ)*. 2005–2025. URL: <https://vesum.nlp.net.ua/>
- *Український правопис*. Київ: Наукова думка, 2019. ISBN 978-966-00-1728-3.
- Тоцька Н. І. *Сучасна українська літературна мова: Фонетика, орфоепія, графіка, орфографія*. Київ: Вища школа, 1981.
- Жовтобрюх М. А., Кулик Б. М. *Курс сучасної української літературної мови*. Ч. 1. Київ: Вища школа, 1972.

## License

This project uses **dual licensing** due to third-party data dependencies:

### Code — MIT License

The original source code in this repository (the syllabification algorithm, analysis scripts, notebook structure) is licensed under the [MIT License](LICENSE) — you may use, modify, and distribute it freely, including for commercial purposes.

### Derived Data — CC BY-NC-SA 4.0

Any **derived datasets** produced by this project (e.g. `data/unique_syllables.csv`) are built from the ВЕСУМ dictionary, which is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Per the **ShareAlike** clause, derived data is also under **CC BY-NC-SA 4.0**:

- **BY** — You must give appropriate credit (see attribution below)
- **NC** — You may not use the derived data for commercial purposes
- **SA** — If you remix or build upon the derived data, you must distribute under the same license

### ВЕСУМ Attribution

> Рисін А., Старко В. Великий електронний словник української мови (ВЕСУМ). Версія 6.7.5. 2005–2025. URL: <https://vesum.nlp.net.ua/>
>
> Repository: <https://github.com/brown-uk/dict_uk>
>
> Copyright © 2005–2025 Andriy Rysin, Vasyl Starko, BrUK team.
> Dictionary data licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
> Software licensed under [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html) (not used by this project).
