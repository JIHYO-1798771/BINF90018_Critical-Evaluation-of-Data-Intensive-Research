---
author: Jihyo Lee
student_id: 1798771
date: 2026-07-05
filetype: REPORT.md
assignment: Critical Evaluation of Data-Intensive Research
---

## FAIR principles
### Findable
All data utilized in the publication and functional testing are assigned appropriate persistent identifiers, such as DOIs and GEO accession numbers, ensuring high discoverability. The testing dataset is explicitly referenced within the paper with its corresponding GSE number. 
Because each data file and sample is linked to its respective BioSample code, the metadata clearly and explicitly includes the identifier of the data it describes. Furthermore, these metadata records are registered in a searchable resources, the NCBI database, and are also directly accessible within the GitHub repository and R package directory.
Therefore, the findable principle is highly supported in this study.

### Accessible    
The project utilizes standardized communication protocols, allowing public access to the source code and R package via a GitHub repository. However, direct installation using the repository's instructions failed, requiring alternative workarounds to deploy the package.
Also, attempt to access the provided Docker Hub link directly via a web browser showed an authentication error, indicating that the repository requires additional authentication.
Therefore, the accessible principle is only partially supported in this study.

### Interoperable
The testing datasets utilize widely accepted community vocabularies, including GSE numbers, SRR run numbers, BioProject codes, and BioSample identifiers. Furthermore, the metadata structurally references external biological databases, enabling other researchers to retreieve associated reference genomic data efficiently. Therefore, the interoperable principle is highly supported in this study.

### Reusable
The metadata of the test datasets provides sufficient information to understand the data, including the model organism's details such as species, sex, and phenotype of each sample, the sequencing method used, the sequencing date, and the developmental states that serve as the criteria for sample division to identify DEGs. However, a license regarding the use of the test datasets cannot be found, which is judged to be because the data is not the original author's primary output. On the other hand, the license for the source code, which is the original author's output, is sufficiently detailed in the LICENSE.md file. Additionally, since this tool integrates the standard RNA-Sequencing protocols used in the academic community, the input and output files satisfy community standards by selecting the commonly accepted types for each process.

Also, the paper referred that "The SeqExpressionAnalyser software is compatible with any operating system that supports R, ensuring consistent results and making it a versatile and reliable tool for bioinformatics research." According to this passage, the fact that the tool can be accessed in all operating environments makes it reusable. However, it also referrd that "As the SeqExpressionAnalyser is typically installed on local systems, its performance may vary based on hardware specifications." That is, because the program runs in a local environment, the performance of it depends on machine performance, which does not support the reusable principle.

### Improvement
The paper can improve the Accessible principle by providing proper access methods to the program. First, the R package installation was impossible even when using the exact code specified in the program's README.md file, which is expected to be caused by a directory hierarchy issue within the GitHub repository. Similarly, the Docker image link mentioned in the paper triggered an authentication error. However, it could be operated normally by navigating to the upper directory of the repository. Therefore, releasing a new version that resolves these problems after proper installation testing would significantly increase the accessibility of this study.

## Reproducibility and sustainability
First, issues were encountered during the program installation and execution processes as mentioned above. Additionally, when attempting to run the program after installation, execution was impossible because critical dependency R packages were not automatically installed. Therefore, the reproducibility of this study could be improved by either updating the installation script to include these dependency packages automatically or by documenting them clearly in the README.md file or user guide.

Furthermore, although each stage of the RNA-Sequencing workflow was reproduced following the user guide, the process could not proceed with the built-in test data from the "Alignment to Reference Genome" step, requiring an external reference genome file. Consequently, a 2GB Mus musculus genome data file was downloaded from NCBI. However, the program initially failed to process it due to default file size restrictions. After inputting additional code to alter the file size limits, the process was executed with the same file, but it stalled for several hours without generating any output, preventing the downstream steps from being executed. Considering that various genome files possess substantial file sizes, the program may not be practically utilized for diverse model organisms. Moreover, while the test dataset was provided, there was no mention of which specific parameters should be used or what exact outputs should be derived. Considering these limitations, the reproducibility of this system is low.

Fundamentally, since the program is structured around well-managed and widely used R packages as its building blocks, the sustainability of the SeqExpressionAnalyser program is stable as long as those underlying packages remain functional.

## Critical analysis
As stated in the conclusion of the paper, the program is currently in a development phase aimed at more universal application. At present, it focuses primarily on preprocessing and DGE analysis, lacking comprehensive downstream functional analyses such as pathway enrichment, Gene Ontology analysis, and Gene Set Enrichment Analysis. Furthermore, specialized RNA-Sequencing datasets may not be fully compatible with the underlying Bioconductor packages, which could require additional modifications to proceed with the analysis. Additionally, because it was fundamentally developed for short-read sequencing data, it is not suitable for long-read sequencing data analysis. However, the advantage of this study is that the issues could be resolved to some extent by applying modifications to the original source code, as it is open to public via GitHub and allows other researchers to change it.

These limitations lower the study's broad application and reproducibility. However, considering that the program was published only a year ago and the authors have explicitly mentioned these points as future improvements, these constraints can be viewed as areas that will be gradually resolved.


## AI Usage
- AI Version: Gemini 3.5 Flash
- Period of Usage: From 2026-07-04 to 2026-07-05
- Usage Details:
  - Analyzed the causes of errors encountered during the R package installation and derived solutions.
  - Resolved application execution issues caused by input data size and generated code to modify input data size constraints.
  - Conducted grammatical corrections and refinement of expressions after drafting initial scripts.
