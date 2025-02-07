 # BRISMA: A Standardized Protocol for Conducting Bibliometric Reviews (Bibliometric Reporting Items for Systematic Mapping and Analysis)

*(Based on Donthu et al. (2021), Aria & Cuccurullo (2017), and Paul & Criado (2020))*

## 1. Identification Phase (Defining Scope and Data Sources)

### 1.1 Define Research Objectives and Scope
A bibliometric review must have a well-defined objective. The research questions will determine the type of bibliometric techniques used.

#### Examples of Research Questions and Corresponding Techniques

| Research Question | Type of Analysis | Example from Literature |
|-------------------|-----------------|--------------------------|
| What are the most influential papers in a field? | Citation Analysis | Identifying landmark papers in frequency estimation research (Donthu et al., 2021) |
| How has research on Kalman Filters for Power Systems evolved over time? | Co-citation Analysis | Mapping the intellectual roots of Kalman Filter applications (Aria & Cuccurullo, 2017) |
| Which countries and institutions are leading in a research domain? | Performance Analysis | Evaluating author productivity in machine learning for power grids |
| What are the main thematic clusters in bibliometric analysis? | Co-word Analysis | Identifying clusters of topics in bibliometric research (Paul & Criado, 2020) |
| How do authors collaborate across countries? | Co-authorship Network Analysis | Examining international collaboration in AI research |

📌 **Example:** A bibliometric review of "Power Systems Frequency Estimation using Kalman Filters" may focus on the most cited papers, co-citation networks of seminal works, and keyword trends over time.

### 1.2 Database Selection
Selecting the right databases depends on the field of study and data accessibility.

#### Recommended Databases for Bibliometric Reviews
- **Scopus** (Broad multidisciplinary coverage, detailed citation metrics)
- **Web of Science (WoS)** (High-quality, curated journal indexing)
- **Dimensions** (Free access, full-text linking)
- **Google Scholar** (Covers grey literature but includes non-peer-reviewed sources)
- **Microsoft Academic, PubMed, arXiv** (Discipline-specific resources)

📌 **Example Selection Strategy:** A study on "Bibliometric Analysis in Power Systems" may use Scopus and WoS to collect peer-reviewed articles while including Google Scholar for broader coverage.

### 1.3 Search Strategy
A structured Boolean search query ensures reproducibility.

#### Example Search Query
```sql
(TITLE-ABS-KEY("power system frequency estimation") 
OR TITLE-ABS-KEY("Kalman Filter in power systems")) 
AND (LIMIT-TO(DOCTYPE, "ar") OR LIMIT-TO(DOCTYPE, "cp")) 
AND (LIMIT-TO(SRCTYPE, "j") OR LIMIT-TO(SRCTYPE, "c"))
```
**Filters Applied:**
- **Years:** 2000-2024
- **Languages:** English
- **Document Types:** Articles, conference papers

### 1.4 Inclusion and Exclusion Criteria
Define clear selection criteria to maintain study relevance.

| Criteria | Inclusion | Exclusion |
|----------|----------|----------|
| **Timeframe** | 2000-2024 | Papers before 2000 |
| **Document Type** | Journal articles, conference proceedings | Editorials, non-peer-reviewed sources |
| **Language** | English | Non-English papers |
| **Relevance** | Papers related to power system estimation | General control systems papers |

📌 **Example Justification:** A bibliometric review of "Machine Learning for Power System Estimation" should exclude general AI papers to maintain specificity.

---

## 2. Screening Phase (Data Processing & Cleaning)

### 2.1 Data Export & Standardization
- Export bibliographic metadata in **BibTeX, RIS, CSV** formats.
- **Software:** VOSviewer, Bibliometrix (R), CiteSpace, Gephi.

📌 **Example:** A Scopus export contains metadata fields like **Author, Title, Abstract, Year, Source, DOI, Keywords**.

### 2.2 Data Cleaning & Refinement
- Standardize **author names** (e.g., "J. Smith" vs. "John Smith").
- Disambiguate **affiliations** (e.g., "MIT" vs. "Massachusetts Institute of Technology").
- Normalize **journal names** for consistency.
- Remove **incomplete records**.

📌 **Example:** An author with multiple versions of their name should be merged into a single entity.

### 2.3 Initial Descriptive Analysis
Perform an initial analysis of dataset characteristics.

| Metric | Indicator |
|--------|----------|
| **Total publications** | Number of papers in dataset |
| **Annual publication trend** | Growth in publications over years |
| **Top authors** | Most productive researchers |
| **Top journals** | Key publication venues |

📌 **Example Output (Biblioshiny R tool):**
- **2000-2024:** 620 papers on frequency estimation.
- **Top Journal:** IEEE Transactions on Power Systems.
- **Top Author:** P. Kundur.

---

## 3. Analysis Phase (Bibliometric Techniques Selection)

### 3.1 Performance Analysis
Measures productivity and impact.

| Metric | Question Answered |
|--------|------------------|
| **Total Publications** | Who are the most productive researchers? |
| **Citation Count** | Which papers have had the highest impact? |
| **h-index** | How influential are key authors? |

### 3.2 Science Mapping
- **Co-citation Analysis:** Mapping foundational works on Kalman Filters in power systems.
- **Bibliographic Coupling:** Identifying recent applications of AI in frequency estimation.
- **Co-word Analysis:** Identifying thematic research trends.
- **Co-authorship Network:** Analyzing research collaboration.

---

## 4. Synthesis & Interpretation Phase
- Identify **research clusters** using hierarchical clustering.
- Compare research evolution with **temporal co-citation analysis**.

📌 **Example:** A thematic evolution map (Biblioshiny) shows the rise of "Deep Learning for Power Systems" from **2018 onward**.

---

## 5. Reporting & Validation

### 5.1 Structured Results Presentation
- **Tables** (Top authors, journals, institutions)
- **Graphs** (Publication trends)
- **Network visualizations** (Co-citation, keyword trends)

### 5.2 Future Research Directions
- Identifying gaps in methodology (e.g., need for hybrid ML models).
- Emerging themes (e.g., AI-driven power system estimators).

### 5.3 Limitations & Bias Control
- **Database bias** (e.g., limited WoS coverage).
- **Self-citation issues** in performance metrics.

---

## 6. Reproducibility & Open Science
- **Code & data sharing** (e.g., GitHub, Zenodo).
- **BRISMA Flow Diagram** (similar to PRISMA).

📌 **Example:** A GitHub repository including R scripts and cleaned datasets ensures transparency and reproducibility.
