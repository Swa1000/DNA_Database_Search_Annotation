# DNA_Database_Search_Annotation
A Bioinformatics project that uses Python, Biopython, and NCBI BLAST to perform DNA sequence similarity searches, identify matching sequences, analyze sequence identity, query coverage, and E-values, and generate an annotated results table.
# Task 02: Database Search and Annotation

## Project Overview
This project performs a database search and annotation of a DNA sequence using the NCBI BLAST database and Biopython.

The objective is to identify similar DNA sequences in public biological databases and interpret the results using sequence identity, query coverage, and E-value.

## Aim
To search a DNA sequence against a public nucleotide database, identify similar sequences, and annotate the best matches using bioinformatics tools.

## Tools and Technologies
- Python
- Biopython
- NCBI BLAST (BLASTn)
- NCBI Nucleotide Database
- Google Colab
- Microsoft Excel

## Query Sequence
- Accession ID: NC_012920.1
- Organism: Homo sapiens
- Sequence type: Mitochondrial DNA
- Sequence length: 16,569 base pairs

## Methodology
1. Retrieved the human mitochondrial reference sequence from NCBI using Biopython.
2. Saved the sequence in FASTA format.
3. Performed a nucleotide BLAST search against the NCBI nucleotide database.
4. Retrieved and examined the BLAST results.
5. Calculated sequence identity and query coverage for the top five matches.
6. Generated an annotation table containing accession numbers, descriptions, identity, query coverage, and E-values.
7. Organized the results in CSV and Excel formats.

## Files in This Repository
- `query_sequence.fasta` – Input DNA sequence.
- `blast_results.xml` – BLAST search results.
- `annotation_table.csv` – Annotation of the top five sequence matches.
- `BHX1231EF014-Alignment-HitTable.csv` – Raw BLAST data and annotation table.

## Conclusion
The project demonstrates how bioinformatics tools can be used to retrieve DNA sequences, perform similarity searches, and interpret sequence alignment results. It provides practical experience in sequence analysis, database searching, and biological annotation.

## References
- [NCBI Nucleotide Database](https://www.ncbi.nlm.nih.gov/nuccore/)
- [NCBI BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi)
- [Biopython Documentation](https://biopython.org/wiki/Documentation)
