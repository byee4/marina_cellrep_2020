# Evaluation of Engineered CRISPR-Cas-Mediated Systems for Site-Specific RNA Editing

Notebooks and scripts for the sequencing analyses (Figures 2-5 and the related supplemental figures) in:

> Marina RJ, Brannan KW, Dong KD, Yee BA, Yeo GW. *Cell Reports* 2020;33(5):108350. https://doi.org/10.1016/j.celrep.2020.108350

RNA-seq data: Gene Expression Omnibus [GSE152684](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE152684).

This repository contains B. Yee's code: `notebooks/targeted_editing/08_analyze_editing/pilup_maps.ipynb`.
All other analyses were written by R. J. Marina and are not included. They are listed below by path
under `ryan_marina/`, which in the TSCC working copy of this repository links to the original files.
Only the final version of each analysis step is listed - the one whose outputs are the published
numbers and figures.

## Targeted-amplicon NGS (Figures 2D, 2E, 3E, 3F)

| File | Description |
|---|---|
| `ryan_marina/targeted_editing/*/align_and_sort.sh` | `bwa mem -t 8` against hg19 followed by `samtools view -S -b`, run per sequencing batch (`20190219_batch1`, `20190607_batch2-4`, a Cas13d batch, the four `ACTB_alignment2` batches, and the 2020 ACTB redo batch). |
| `notebooks/targeted_editing/08_analyze_editing/pilup_maps.ipynb` | Sorts and indexes the amplicon BAMs (RM01-RM42), checks reads map to the expected amplicon, builds per-position base-count pileups with pysam over 75 nt at CYFIP2 (hg19 chr5:156,736,768-156,736,843) and ACTB (hg19 chr7:5,567,331-5,567,406), and writes per-position A/C/G/T percentages as TSVs and bar plots. |
| `ryan_marina/targeted_editing/actb_editing_redo/analysis/pileups/convert_tsv_tables.ipynb` | Converts the ACTB-redo pileup tables to percent-edited tables for plotting. |

## Transcriptome-wide RNA-seq (Figures 4, 5, S4, S5)

Run in this order; each row consumes the previous row's output.

| File | Description |
|---|---|
| `ryan_marina/adar2_global_rnaseq_2/rnaseq/scripts/*.yaml` | Yeo lab RNA-seq pipeline manifests (hg19): paired-end runs for the Cas9 and CYFIP2-gRNA libraries, the reprocessed round-2 libraries, and the single-end untransfected 293XT controls. |
| `ryan_marina/adar2_global_rnaseq_2/downsampling/generate_json_manifests_downsampled.ipynb` | Writes the SAILOR JSON manifest for each of the 14 libraries used in the published analysis (the downsampled CYFIP2-gRNA libraries plus their full-depth NT counterparts). |
| `ryan_marina/adar2_global_rnaseq_2/downsampling/cyfip2_cas13d_round2_sailor2.sh` | PBS array job that runs SAILOR on those 14 manifests. |
| `ryan_marina/adar2_global_rnaseq_2/sailor/generate_json_manifests_se_controls.ipynb`, `ryan_marina/adar2_global_rnaseq_2/sailor/xt_control_sailor.sh` | SAILOR manifests and job for the single-end untransfected 293XT controls. |
| `ryan_marina/adar2_global_rnaseq_2/combining_beds/combining_beds_round3_downsampled.ipynb` | Merges the forward- and reverse-strand SAILOR BEDs per sample. |
| `ryan_marina/adar2_global_rnaseq_2/combining_beds/combining_beds_downsampled_combined_controls.ipynb` | Same merge for the combined untransfected controls. |
| `ryan_marina/adar2_global_rnaseq_2/sailor_analysis/annotating/cas_annotating_beds_round3_downsamled.ipynb` and `ryan_marina/adar2_global_rnaseq_2/sailor_analysis/annotating/annotate_adar2_edits_13d.sh` | Generates and runs the region-annotation commands against GENCODE v19 for the 14 libraries, and parses the annotated BEDs. |
| `ryan_marina/adar2_global_rnaseq_2/sailor_analysis/annotating/cas13d_annotating_beds_downsamled.ipynb` | Annotation of the Cas13d round-2 libraries, used by the consensus and filtering notebooks below. |
| `ryan_marina/adar2_global_rnaseq_2/sailor_analysis/filtering/filtering_events_cas13d_round2.ipynb` | Filters annotated BEDs on confidence and coverage; the published analysis uses confidence >= 0.9 and coverage >= 5 reads. |
| `ryan_marina/adar2_global_rnaseq_2/sailor_analysis/intersecting/consensus_sites_4.ipynb` | Intersects replicate BEDs to define sites called in both replicates. |
| `ryan_marina/adar2_global_rnaseq_2/sailor_analysis/intersecting/background_sites.ipynb` | Compares edits against the untransfected-control and known-editing-site background (Figures S4B, S4C). |
| `ryan_marina/adar2_global_rnaseq_2/sailor_analysis/downsampled_pairs/downsampled_combine_and_compare.ipynb` | The published consensus analysis: filters at confidence > 0.9, intersects replicate pairs per condition, recomputes per-site editing rate from pooled replicate coverage, and writes the final per-condition site tables (Figures 4B-4D). |
| `ryan_marina/adar2_global_rnaseq_2/sailor_analysis/downsampled_pairs/editing_count_distribution.ipynb` | Editing-count and editing-rate distributions per condition (Figures 4B, 5B). |
| `ryan_marina/adar2_global_rnaseq_2/sailor_analysis/downsampled_pairs/snpeff_edits.sh` and `.../downsampled_pairs/coding_mutations.ipynb` | SnpEff variant-effect prediction for edits in coding sequence, and the summary of predicted missense consequences (Figure S5B). |
| `ryan_marina/adar2_global_rnaseq_2/sailor_analysis/stats_and_plotting/comparing_edits.ipynb` | Region distributions and per-condition edit comparisons (Figures 5A, S5A). |
| `ryan_marina/adar2_global_rnaseq_2/sailor_analysis/stats_and_plotting/plotting_scatters_final.ipynb` | Pairwise editing-rate scatterplots and the three-way Venn (Figures 4C, 4D). |
| `ryan_marina/adar2_global_rnaseq_2/sailor_analysis/stats_and_plotting/counting_known_sites.ipynb` | Overlap with RADAR known A-to-I editing sites (Figure S4B). |
| `ryan_marina/adar2_global_rnaseq_2/counts/*.sh`, `ryan_marina/adar2_global_rnaseq_2/downsampling/output/*featurecounts.sh` | `featureCounts` quantitation against GENCODE v19, on full-depth and downsampled BAMs. |
| `ryan_marina/adar2_global_rnaseq_2/sailor_analysis/stats_and_plotting/counts_quant.ipynb`, `ryan_marina/adar2_global_rnaseq_2/downsampling/output/counts_plotting.ipynb` | TPM/count summaries of the fusion-protein and library expression (Figure S4A). |

## Tools and versions

Targeted amplicon: FastQC, BWA 0.7.15-r1140 (`bwa mem -t 8`), samtools. Transcriptome-wide: Cutadapt 1.14,
STAR 2.5.2b against hg19 (GRCh37), samtools 1.5, `samtools view -bs` downsampling to 16-35 M mapped read
pairs, featureCounts/Subread 1.5.0, SAILOR 1.1.0 (https://github.com/YeoLab/sailor; used for the published results, as
loaded by the job scripts - the paper's Methods cite version 1.0.4) with hg19 Common SNPs
(147), GENCODE release 19 (GRCh37.p13) annotations, bedtools/pybedtools, WebLogo 3 and SnpEff.

## Notes

- `pilup_maps.ipynb` is Python 2.7.15 (`python2-essential` kernel); R. J. Marina's notebooks are
  Python 3.6.7 (`python3-essential`), per the notebook kernelspecs.
- Notebook outputs, execution counts and per-cell metadata were cleared; code is unmodified.
- Paths in the notebook refer to the original working directories on the UCSD TSCC cluster. No data, BAMs, BEDs, genome FASTAs or annotation files are included.

## License

See `LICENSE` (UC Regents, non-commercial academic use).
