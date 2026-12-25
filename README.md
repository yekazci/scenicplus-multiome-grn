# scenicplus-multiome-grn

This repository infers a gene regulatory network from single-cell multiome data using
SCENIC+. It takes paired snRNA-seq and snATAC-seq from Zhu et al. 2023 (GEO GSE204684) and
returns eRegulons: transcription factors linked to the enhancers they act through and the
genes they regulate. It is a set of Jupyter notebooks, run on an HPC cluster.

## What it does

Eight notebooks in `notebooks/`, numbered in the order they run. The two assays are processed
separately and only meet at step 7.

| | notebook | what it does |
|---|---|---|
| 01 | `rna_preprocess` | scanpy: filtering, normalisation, clustering of the RNA side |
| 02 | `gene_symbol_mapping` | pybiomart: Ensembl IDs to gene symbols, so both assays share one vocabulary |
| 03 | `atac_feature_filtering` | episcanpy: peak filtering by variability, 7,269 cells |
| 04 | `cistopic_object` | pycisTopic object, then LDA topic modelling with Mallet |
| 05 | `topic_modelling_and_umap` | model selection, topic exploration, UMAP |
| 06 | `candidate_enhancers_pycistarget` | topic binarisation, accessibility imputation, differentially accessible regions, motif enrichment with pycistarget |
| 07 | `scenicplus_object_and_run` | builds the SCENIC+ object from both assays and runs the inference |
| 08 | `eregulon_evaluation` | eRegulon AUC, regulon specificity scores, dotplots and heatmaps |

A small R script in `scripts/` converts the published peak count matrix from RDS to
MatrixMarket, which is what gets the ATAC data out of R and into Python in the first place.

## How the two assays come together

Neither assay answers the question on its own. ATAC says which regions are open in which
cells but not what they do. RNA says which genes are expressed but not through which
regulatory elements.

Topic modelling is what makes the ATAC side usable. Instead of treating each peak
separately, LDA groups peaks into topics that vary together across cells, which both reduces
the dimensionality and gives region sets worth running motif enrichment on. That enrichment,
step 6, is where transcription factors first enter: a topic enriched for a factor's motif
becomes a candidate set of enhancers for that factor.

Step 7 joins the two. SCENIC+ links a region to a gene when their accessibility and
expression covary across cells, and links a factor to that region when the motif is there and
the factor's own expression tracks it. An eRegulon is the surviving triple: factor, regions,
target genes.

The reason this is worth more than motif enrichment alone is that a motif being present in an
open region says nothing about whether the factor is expressed in those cells, or whether the
nearby gene responds. Requiring all three to agree across cells is a stricter test.

## The exploratory notebooks

`notebooks/exploratory/` holds twelve more, kept deliberately. They are the working record:
the episcanpy tutorials I worked through, two earlier preprocessing attempts and their
revised versions, cell subsampling trials, and the first SCENIC+ object build before it was
condensed into step 7.

One of them is called `cistopic_mallet_modelling_error.ipynb`, and it stays because getting
Mallet to run under pycisTopic took real work and the record of what failed is useful.

None of these are part of the pipeline. Read `notebooks/` for that.

## Requirements

SCENIC+ and its stack: pycisTopic, pycistarget, scanpy, episcanpy, anndata, pyranges,
pybiomart. Mallet for LDA topic modelling, which runs outside Python and was the most
difficult part of the setup. An HPC cluster, since topic modelling and the SCENIC+ run are
both expensive.

Every notebook ends with `session_info` output, so the versions each one ran under are
recorded in the notebook itself.

## Limits

This is an analysis of one published dataset, not a general-purpose tool. Paths inside the
notebooks point at the cluster they were run on and would need changing.

The notebooks carry their outputs, so they can be read without being re-run. They have not
been re-executed since.

## Credit

Built on SCENIC+ (Bravo González-Blas et al., Nature Methods 2023), pycisTopic, pycistarget
and Mallet. Data from Zhu et al. 2023, GEO GSE204684.
