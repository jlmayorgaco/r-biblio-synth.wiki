# R BiblioSynth

## Overview
**R BiblioSynth** is an advanced bibliometric analysis tool designed to generate **publish-ready bibliometric reports**. It automates the extraction, processing, and visualization of bibliographic data, including **auto-generated conclusions, summaries, and structured outlines**. The tool seamlessly integrates with Zotero collections and Scopus/BibTeX files, providing deep insights into research trends, authorship, and publication impact.

## Features
- **Automated bibliometric report generation** with conclusions and summaries.
- Import and process **Scopus BibTeX** and **Zotero collections**.
- Perform bibliometric analysis (author impact, collaboration networks, keyword trends, etc.).
- Fit and visualize growth models (**logistic, linear, exponential**).
- Detect **outliers and trend change points** in time series data.
- Generate **IEEE-styled plots** and visualizations.
- Structured output formats in **JSON, CSV, and LaTeX-ready PDF**.
- Apply **machine learning techniques** for automated insight extraction.

## Installation
### Prerequisites
Ensure you have the following installed:
- **R (latest version)**
- **RStudio (recommended)**
- Required R packages:
  ```r
  install.packages(c("bibliometrix", "ggplot2", "dplyr", "tidyverse", "jsonlite", "rmarkdown", "knitr"))
  ```
- **Python** (for optional ML components)

### Clone the Repository
```sh
git clone https://github.com/jlmayorgaco/r-biblio-synth.git
cd r-biblio-synth
```

### Run the Tool
1. Open RStudio and load the main script:
   ```r
   source("main.R")
   ```
2. Follow the interactive prompts to **load data and generate reports**.

## Usage
1. **Load Data**: Import a Scopus BibTeX or a cleaned Zotero collection.
2. **Run Analysis**:
   - Compute **bibliometric indicators**.
   - Analyze **trends and collaboration networks**.
   - Generate **outlines and summaries** for reports.
3. **Visualize Results**:
   - Create **publication maps, author networks, and keyword evolution plots**.
4. **Generate Reports**:
   - **Auto-generate LaTeX/PDF reports** ready for publication.
   - Include structured conclusions and summaries.

## Contribution
Contributions are welcome! If you'd like to improve **R BiblioSynth**, follow these steps:
1. **Fork the repository**.
2. **Create a new branch** (`feature-xyz`).
3. **Commit your changes** with clear messages.
4. **Submit a Pull Request (PR)**.

## License
This project is licensed under the **MIT License**.

## Contact
For any questions or collaboration opportunities, open an **Issue** or reach out via GitHub Discussions.