This section documents the initial directory structure establishment and creation of sym links pointing to the pre-staged *Arabidopsis thaliana* dataset, and verification of software environments.

## Workspace and coding

```bash
# 1. Navigate to the cloned GitHub repository root directory
cd /lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-RNASeq

# 2. Create standardized project subdirectories
mkdir -p raw_data reference scripts logs \
  results/01_qc_raw \
  results/02_trimmed \
  results/03_alignment/star_index \
  results/03_alignment/samtools_stats \
  results/04_counts \
  results/05_deseq2 \
  results/06_enrichment

# 3. Create sym links to raw paired-end FASTQ files, metadata, and TAIR10.1 reference files
ln -sf /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/*.fastq.gz raw_data/
ln -sf /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/metadata.txt raw_data/
ln -sf /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/reference/* reference/

# 4. Verify symbolic links and inspect sample metadata columns
ls -lh raw_data/ reference/
awk 'NR==1 {print \$7 "\t" \$4 "\t" \$2 "\t" \$9} NR>1 {print \$8 "\t" \$4 "\t" \$2 "\t" \$10}' raw_data/metadata.txt
```

## Software environment verification
* **Conda environment `snps`:** Includes `fastqc` (v0.12.1), `multiqc` (v1.35), `fastp` (v1.3.7), and `samtools` (v1.24).
* **ISAAC (`module load`):** Provides `star/2.7.6a` and `hisat2/2.2.0`.
* **Course shared environments (`/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/`):** Conteins `conda/featurecounts` and pre-installed R libraries (`DESeq2`, `clusterProfiler`, `org.At.tair.db`, `EnhancedVolcano`, `ggplot2`).

## Results
* **Linked Raw FASTQ:** `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-RNASeq/raw_data/`
* **Linked reference genome and annotation:** `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-RNASeq/reference/`
