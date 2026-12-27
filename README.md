# 🧬 Bacteriophage phiX174 Genome Annotation & FASTQ Quality Control
## 📌 Project Overview
This project demonstrates automated retrieval of viral genomic data from the NCBI GenBank database, extraction of protein-coding sequences (CDS), *in silico* translation, and sequencing read quality control (FASTQ Phred score filtering) using Python and Biopython.

## 🔬 Key Tasks & Biological Workflow
- **Automated NCBI Entrez Retrieval:** Programmatically fetched the complete circular genome of *Escherichia phage phiX174* (`NC_001422`, **5,386 bp**) in GenBank format via the NCBI Entrez API.
- **Genomic Feature Parsing & Translation:** Extracted all **11 coding sequences (CDS)** with their functional protein annotations and translated the primary replication initiation gene (**1,542 bp**) into its corresponding amino acid sequence.
- **Sequencing Quality Control (QC):** Implemented a Phred quality score parser for raw `FASTQ` reads to automatically filter out low-confidence base calls (threshold: mean Phred score $\ge 25$).

## 📁 Repository Structure
- `notebook/` — Fully documented, reproducible Jupyter Notebook (`01_phix174_annotation_and_qc.ipynb`).

## 🛠️ Tech Stack-
- **Language:** Python 3
- **Libraries:** Biopython (`Bio.Entrez`, `Bio.SeqIO`)
