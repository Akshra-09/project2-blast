# BLAST Sequence Analysis and Annotation

## About the Project
This project performs sequence similarity analysis using **BLAST (Basic Local Alignment Search Tool)** to identify similar biological sequences from a query FASTA file.

The project analyzes BLAST results and organizes important sequence information, including organism names, accession numbers, query coverage, and percentage identity.

## Objectives
- Perform sequence similarity searching using BLAST.
- Analyze biological sequence alignment results.
- Identify similar sequences and their corresponding organisms.
- Extract important annotation information.
- Organize the top BLAST hits into CSV files.

## Tools and Technologies
- **NCBI BLAST** – Sequence similarity searching.
- **FASTA** – Biological sequence input format.
- **XML** – BLAST result storage format.
- **CSV** – Structured annotation and result tables.
- **Python** – For processing and organizing sequence analysis data.

## Project Files

| File | Description |
|---|---|
| `query.fasta` | Input biological query sequence. |
| `blast_result.xml` | BLAST output in XML format. |
| `blast_hits.csv` | Extracted BLAST hit information. |
| `annotation_table.csv` | Annotation details of the top 10 BLAST hits. |
| `README.md` | Project documentation. |

## Analysis Parameters
The annotation table includes:
- Rank (excluding self-hit)
- Sequence description
- Organism
- Accession number
- Query coverage (%)
- Percentage identity

## Results
The BLAST analysis identifies sequences similar to the submitted query sequence.

The top 10 hits are organized in `annotation_table.csv`, containing information about sequence descriptions, organisms, accession numbers, query coverage, and percentage identity.

### Biological Interpretation

The BLASTn search was performed using the complete human mitochondrial genome (NC_012920.1) against the NCBI core_nt database.

The top 10 non-self hits showed 99.994% sequence identity and 100% query coverage, with an E-value of 0.0. All matching sequences belonged to *Homo sapiens*.

These results indicate extremely high sequence similarity between the query and the retrieved human mitochondrial genome sequences. Minor differences, including nucleotide mismatches and gap openings, were observed among individual alignments.

The findings demonstrate strong similarity among the retrieved human mitochondrial sequences. However, sequence similarity alone does not establish identical biological function or clinical significance.
The results can help understand sequence similarity and identify potential biological relationships.

## Learning Outcomes
Through this project, I learned:
- The fundamentals of sequence similarity searching.
- How to work with FASTA and BLAST XML files.
- How to interpret BLAST alignment results.
- How to extract biological annotation information.
- How to organize bioinformatics results in CSV format.

## Author
**Akshra Jain**  
B.Tech Bioinformatics Student  
GitHub: [Akshra-09](https://github.com/Akshra-09)

---

*This project was developed as part of my bioinformatics learning and practical experience with sequence analysis.*



