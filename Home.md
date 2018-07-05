# Trinotate: Transcriptome Functional Annotation and Analysis
![logo](https://github.com/Trinotate/Trinotate.github.io/blob/master/images/TrinotateLogo.png)

## Trinotate Breaking News
- March, 2016: Trinity V3.0 is released.  New features include:
- include custom protein database search results
- autoTrinotate script for automating all computations and loading the database.
- Kegg annotations are now reported.
- Make your own 'fresh' boilerplate database anytime, or use a pre-generated one. Your choice.
- Lighttpd webserver support for TrinotateWeb
- Boilerplate database is now tiny compared to previous versions.
- Uniprot/Trembl/Uniref90 not integrated directly, but searched as a custom database if desired.

## Background

Trinotate is a comprehensive annotation suite designed for automatic functional annotation of transcriptomes, particularly de novo assembled transcriptomes, from model or non-model organisms. Trinotate makes use of a number of different well referenced methods for functional annotation including homology search to known sequence data (BLAST+/SwissProt), protein domain identification (HMMER/PFAM), protein signal peptide and transmembrane domain prediction (signalP/tmHMM), and leveraging various annotation databases (eggNOG/GO/Kegg databases). All functional annotation data derived from the analysis of transcripts is integrated into a SQLite database which allows fast efficient searching for terms with specific qualities related to a desired scientific hypothesis or a means to create a whole annotation report for a transcriptome.

Trinotate includes link:TrinotateWeb.html[TrinotateWeb], which provides a locally-driven web-based graphical interface for navigating transcriptome annotations and analyzing transcript expression and differential expression using the Trinity/RSEM/Bioconductor analysis framework.

![](https://github.com/Trinotate/Trinotate.github.io/blob/master/images/trinityWebLogo.png)