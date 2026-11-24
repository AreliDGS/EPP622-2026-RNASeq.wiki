# Test 4: RNASeq *Arabidopsis thaliana*

This project implements a pipeline to identify differentially expressed genes (DEGs) and enriched biological pathways in *Arabidopsis thaliana* responding to cold stress.

The dataset originates from **BioProject PRJNA815365** (*"CPK28-NLP7 module integrates cold-induced Ca2+ signal and transcriptional reprogramming in Arabidopsis"*, Ding et al., 2022). Paired-end RNA-Seq libraries were sequenced from *Arabidopsis thaliana* Columbia-0 (Col-0) wild-type seedlings under normal temperature control conditions ($0\text{ h}$) and after $3\text{ h}$ of cold treatment ($4^\circ\text{C}$), with three biological replicates per condition ($N = 6$ samples, $12$ FASTQ files).

* **Student Name:** Areli Daniela Gonzalez Sandoval
* **Compute Server:** ISAAC-NG Linux cluster, UTK property
* **Test:** 4 (option 1)
* **Course materials followed:** [EPP 575 RNA-Seq labs](https://github.com/ryandkuster/EPP_575_RNA_26/wiki) (Labs 02–07) and EPP 622:  Module 4 [RNA QC](https://github.com/mestato/EPP622_2026/wiki/RNA-QC), [STAR and Counting Reads](https://github.com/mestato/EPP622_2026/wiki/STAR-and-Counting-Reads), and [DESeq2](https://github.com/mestato/EPP622_2026/wiki/DESeq2-Lab)]

<div align="center">

<img width="500" height="300" alt="plant" src="https://github.com/user-attachments/assets/a0c22706-7192-4cd4-a8c9-bc92004f6243" />

</div>

**Figure 1: *Arabidopsis thaliana*.** Photo © Gabriel Campbell, courtesy of the OregonFlora Field Photo Collection ([Linn County, Oregon, USA, 14 April 2010). Source: [OregonFlora](https://oregonflora.org/collections/individual/index.php?occid=1555707&fromtaxa=1). Licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).


---

## Sample metadata overview

<details>
<summary>Code</summary>

```bash
# Learn about the data, list and enumerate the header of the metadata file
head -n 1 metadata.txt | awk '{for(i=1; i<=NF; i++) print i "\t" $i}'
```

```text
1       study_accession
2       sample_accession
3       experiment_accession
4       run_accession
5       tax_id
6       scientific_name
7       library_name
8       library_strategy
9       read_count
10      study_title
11      experiment_alias
12      fastq_ftp
13      submitted_ftp
14      sra_ftp
15      sample_alias
16      bam_ftp
```
```bash
# Print the columns to create the below table
awk '{print $8 "\t" $4 "\t" $2 "\t" $10}' /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/metadata.txt
```

```text
library_strategy        run_accession   sample_accession        study_title
Col_0h_rep1     SRR18313928     SAMN26586449    25963950
Col_3h_rep1     SRR18313902     SAMN26586449    26889089
Col_3h_rep2     SRR18313922     SAMN26586449    28472222
Col_0h_rep3     SRR18313918     SAMN26586449    24861325
Col_3h_rep3     SRR18313921     SAMN26586449    25054679
Col_0h_rep2     SRR18313927     SAMN26586449    26387873
```
</details>

| Sample ID | Condition | Timepoint | Replicate | SRA Run ID | BioSample | Read Pairs |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Col_0h_rep1` | Control | 0h | Rep 1 | `SRR18313928` | `SAMN26586449` | 25,963,950 |
| `Col_0h_rep2` | Control | 0h | Rep 2 | `SRR18313927` | `SAMN26586449` | 26,387,873 |
| `Col_0h_rep3` | Control | 0h | Rep 3 | `SRR18313918` | `SAMN26586449` | 24,861,325 |
| `Col_3h_rep1` | Cold Stress | 3h | Rep 1 | `SRR18313902` | `SAMN26586449` | 26,889,089 |
| `Col_3h_rep2` | Cold Stress | 3h | Rep 2 | `SRR18313922` | `SAMN26586449` | 28,472,222 |
| `Col_3h_rep3` | Cold Stress | 3h | Rep 3 | `SRR18313921` | `SAMN26586449` | 25,054,679 |

---

## Laboratory index
The pipeline documentation is divided into independent modules; use the links below to navigate through each analysis phase:

### Workspace setup
* [[0. Environment setup and data preparation|0.-Environment-setup-and-data-preparation]]
  * Directory infrastructure (`raw_data`, `reference`, `scripts`, `logs`, `results`), sym links to raw datasets, and Conda/module setup.

### Quality control
* [[1. Initial quality control (FastQC + MultiQC)|1.-Initial-quality-control-(FastQC---MultiQC)]]
  * Quality evaluation of raw paired-end samples (`Col_0h` and `Col_3h` replicates).
* [[2. Read trimming and filtering (fastp)|2.-Read-trimming-and-filtering-(fastp)]]
  * Adapter removal, quality filtering, and post-trimming validation via FastQC + MultiQC.

### Alignment and read quantification
* [[3. Alignment to reference genome (STAR + samtools)|3.-Alignment-to-reference-genome-(STAR---samtools)]]
  * Mapping trimmed reads against the *Arabidopsis thaliana* TAIR10.1 reference genome and extracting mapping metrics via `samtools stats` + MultiQC.
* [[4. Gene-level read quantification (featureCounts)|4.-Gene-level-read-quantification-(featureCounts)]]
  * Summarizing aligned reads per gene feature and evaluating assignment/unmapped/multimapping rates.

### Differential expression and functional enrichment
* [[5. Differential gene expression analysis (DESeq2)|5.-Differential-gene-expression-analysis-(DESeq2)]]
  * Statistical modeling, evaluation of *COR* and *CBF* cold-response genes, PCA, and Volcano plot visualization.
* [[6. Functional enrichment analysis (GO + KEGG)|6.-Functional-enrichment-analysis-(GO---KEGG)]]
  * *One step past:* Gene Ontology and KEGG gene set enrichment (GSEA) on all genes ranked by log2 fold change and KEGG pathway over-representation analysis on significant DEGs using `clusterProfiler`.

### Discussion
* [[7. Reflection|7.-Reflection]]
  
---

Results path locations:

* **Pre-trimming MultiQC report:** `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-RNASeq/results/01_qc_raw/multiqc_raw_report.html`
* **Post-trimming MultiQC report:** `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-RNASeq/results/02_trimmed/multiqc_trimmed_report.html`
* **Raw vs trimmed MultiQC report:** `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-RNASeq/results/02_trimmed/multiqc_raw_and_trimmed_report.html`
* **Sorted BAM alignments:** `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-RNASeq/results/03_alignment/*.Aligned.sortedByCoord.out.bam`
* **STAR + samtools stats MultiQC report:** `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-RNASeq/results/03_alignment/multiqc_alignment_report.html`
* **Gene counts matrix (`featureCounts`):** `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-RNASeq/results/04_counts/gene_counts.txt`
* **featureCounts assignment summary:** `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-RNASeq/results/04_counts/gene_counts.txt.summary`
* **DESeq2 differential expression table:** `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-RNASeq/results/05_deseq2/star_featurecounts_results.csv`
* **DESeq2 significant genes (padj < 0.05):** `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-RNASeq/results/05_deseq2/star_featurecounts_sig_results.csv`
* **Enrichment result and plots (PCA, Volcano, GO/KEGG):** `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-RNASeq/results/05_deseq2/` and `/lustre/isaac24/proj/UTK0505/agonza84/EPP622-2026-RNASeq/results/06_enrichment/`
