# Lactase (LCT) Gene Annotation and Coordinate Mapping

This project contains the genomic analysis and coordinate mapping results for the human Lactase (**LCT**) gene on Chromosome 2.

## LCT Gene Properties

| Attribute | Value / Description |
| :--- | :--- |
| **Gene Symbol** | LCT (Lactase) |
| **Ensembl Identifier** | ENSG00000115850 |
| **Primary Expression Tissue** | Small intestine mucosa |
| **Biological Role** | Catalyzes the hydrolysis of lactose (milk sugar) into glucose and galactose |
| **Location** | Chromosome 2: 135,787,850 – 135,837,184 (negative/reverse strand, -) |
| **Reference Genome** | GRCh38.p13 / hg38 |
| **Reference Database** | Ensembl Release 109 via AnnotationHub (Bioconductor) |

---

## Workspace Directory Structure

| Filename | Description |
| :--- | :--- |
| `Screenshot_LCT_IGV.png` | IGV browser view of the LCT gene locus (Task 1) |
| `LCT_gene_assignment.ipynb` | R script notebook for transcript, protein query, and coordinate translation (Tasks 2–4) |
| `LCT_protein_to_genome_map.tsv` | Generated TSV output containing amino-acid-to-genomic coordinates (Task 4) |

---

## Section 1: IGV Browser Visualisation (Screenshot_LCT_IGV.png)

The locus was visualised in the Integrative Genomics Viewer (IGV) on the human hg38 reference genome assembly. 
- **Chromosome Locus:** `chr2`
- **Genomic Boundaries:** `chr2:135,780,000 – 135,845,000`
- **Gene Strand Orientation:** Negative/reverse strand (directional arrow indicators point right to left)
- **Visual Features:** RefSeq All gene annotation shows the exon-intron structure of LCT (exons are shown as vertical blocks, linked by horizontal lines showing splicing direction).

---

## Section 2: Splice Variants / Transcript Summary (Notebook Cell 4)

Queried via `transcripts()` function from the Ensembl database using R. LCT has exactly two annotated splice variants:

1. **ENST00000264162** (Primary protein-coding transcript / MANE Select)
2. **ENST00000452974** (Annotated as nonsense-mediated decay, but contains a translated protein sequence)

---

## Section 3: Protein Products (Notebook Cell 5)

Queried via `proteins()` from the database. Two transcripts translate to annotated proteins:

| # | Protein ID | Parent Transcript | Sequence Length | CDS Integrity |
| :-: | :--- | :--- | :-: | :--- |
| 1 | `ENSP00000264162` | `ENST00000264162` | 1,927 aa | **OK (TRUE)** - Length matches standard CDS |
| 2 | `ENSP00000391231` | `ENST00000452974` | 1,003 aa | **OK (TRUE)** - Length matches standard CDS |

---

## Section 4: Translation-to-Genomic Coordinate Mapping (LCT_protein_to_genome_map.tsv)

Genomic segments encoding LCT proteins were resolved using `proteinToGenome()` in R.
- **Output Format:** Tab-separated values (TSV)
- **Total Mapped Rows:** 23 exonic coding blocks (excluding header)
- **Physical Extent:** `chr2:135,788,327 – 135,837,169` (reverse strand)

### TSV File Schema Description

*   `seqnames`: Chromosome name (2 for all rows)
*   `start`: Genomic start coordinate (GRCh38, 1-based, inclusive, smaller value)
*   `end`: Genomic end coordinate (GRCh38, 1-based, inclusive, larger value)
*   `width`: Genomic width of the coding block (bp)
*   `strand`: Strand direction (`-` for LCT)
*   `protein_id`: Ensembl protein identifier
*   `tx_id`: Parent transcript identifier
*   `exon_id`: Ensembl exon identifier
*   `exon_rank`: Position of the exon in the transcript (1-based, N-terminus to C-terminus direction)
*   `cds_ok`: Validation status (TRUE for both as lengths match)
*   `protein_start`: Mapping start coordinate relative to protein (1 for full sequence)
*   `protein_end`: Mapping end coordinate relative to protein (1927 or 1003)

### Mapped Segments breakdown:
- **ENSP00000264162:** Mapped across 17 coding exons (total coding length = 5,781 bp / 1,927 aa).
- **ENSP00000391231:** Mapped across 6 coding exons (total coding length = 3,009 bp / 1,003 aa).

---

## Instructions for Re-running the Pipeline

1. Upload the `LCT_gene_assignment.ipynb` notebook to a Google Colab notebook environment with an R kernel.
2. Execute cells sequentially.
3. The R script will create `/content/lct_mapping/LCT_protein_to_genome_map.tsv`.
4. Download the generated TSV file from the Colab file tree (left panel).

### Ensembl Configuration and Database version:
```r
hub <- AnnotationHub()
ensembl_db <- hub[["AH119325"]] # Ensembl 109, human assembly GRCh38
```

## References
- [ensembldb Bioconductor Manual](https://www.bioconductor.org/packages/release/bioc/vignettes/ensembldb/inst/doc/coordinate-mapping.html)
- [Ensembl LCT Gene Entry](https://www.ensembl.org/Homo_sapiens/Gene/Summary?g=ENSG00000115850)
- [UCSC Genome Browser LCT Locus](https://genome.ucsc.edu/cgi-bin/hgTracks?db=hg38&position=chr2:135,787,850-135,837,184)
