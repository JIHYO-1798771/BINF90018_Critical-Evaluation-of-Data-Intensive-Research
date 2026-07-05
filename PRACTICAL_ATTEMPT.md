---
author: Jihyo Lee
student_id: 1798771
date: 2026-07-05
filetype: PRACTICAL_ATTEMPT.md
assignment: Critical Evaluation of Data-Intensive Research
---

# SeqExpressionAnalyzer Test
#### ATTEMPT
Reproduced the workflow of SeqExpressionAnlyzer in web application environment, accessed via RStudio, utilizing built-in data for testing.
Workflow consists of processes below:
- Data Setup
- Quality Assessment
- Filtering and Trimming
- Alignment to Reference Genome
- Read Counting
- Differential Expression Analysis

#### Code
```
install.packages("devtools")
library(devtools)
install_github("sanaeesskhayry/SeqExpressionAnalyser")
# Failed

BiocManager::install(c('Rqc', 'QuasR', 'Rsubread', 'DESeq2', 'EnhancedVolcano', 'apeglm'))
devtools::install_github("sanaeesskhayry/SeqExpressionAnalyser", subdir = "SeqExpressionAnalyser")
# Installed

library(SeqExpressionAnalyser)
runAnalyser()
# Open web application

options(shiny.maxRequestSize = 5000 * 1024^2)
# overriding the tool's default file size restrictions
```

#### Environment
- Windows 11
- R version 4.5.3
- RStudio

#### Results
- Partial success: From Data Setup to Filtering and Trimming
- Partial failure: From Alignment to Reference Genome to Differential Expression Analysis
- Data Setup
![Data Setup](https://github.com/user-attachments/assets/0774781b-440f-4a78-a1fc-37e8eb91d8da)
- Quality Assessment
![Quality Assessment](https://github.com/user-attachments/assets/6fc428b5-cda6-4cab-9302-e32923670650)
- Filtering and Trimming
![Filtering and Trimming](https://github.com/user-attachments/assets/eab7b007-edaa-4e62-8c86-6d768f820425)

#### Reflection
Test of SeqExpressionAnalyser executed until Filtering and Trimming step.
From Alignment to Reference Genome step, the package lacked pre-packaged reference data.
Test of the step utilizing the genome data of Mus musculus downloaded from NCBI (version: GCF_000001635.27).
Uploading of the genome data into SeqExpressionAnalyser program failed due to file size restrictions.
Subsequently, an alternative attempt with the same genome data was executed by overriding the tool's default file size restrictions
However, process stalled for several hours without generating any output.
Therefore, verification of the remaining downstream stages could not be completed.
![Alignment to Reference Genome](https://github.com/user-attachments/assets/d168674b-46d0-4ae1-b019-f19d15be7a09)
