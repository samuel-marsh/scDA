
<!-- README.md is generated from README.Rmd. Please edit that file -->

# scDA

<!-- badges: start -->

<!-- badges: end -->

R Package that gathers multiple different methods for differential
abundance testing and plotting for use with scRNA-seq data

scDA provides unified interface for multiple different differential
abundance (DA) methods starting with either Seurat or
SingleCellExperiment (SCE) objects. scDA also contains basic plotting
functions for visualization of DA results and cell proportions.

## Installation

You can install the development version of scDA from
[GitHub](https://github.com/) with:

``` r
# install.packages("pak")
pak::pak("samuel-marsh/scDA")
```

## Proposed Methods to Include:

### MASC: Mixed-effects association testing for single cells

- [Fonseca et al., 2018](https://doi.org/10.1126/scitranslmed.aaq0305)
- [MASC GitHub](https://github.com/immunogenomics/masc)

### miloR: Differential neighbourhood abundance testing on a graph

- [Dann et al., 2022](https://doi.org/10.1038/s41587-021-01033-z)
- [miloR Bioconductor](https://bioconductor.org/packages/miloR/)

### cna: Covarying neighborhood analysis

- [Reshef et al., 2022](https://doi.org/10.1038/s41587-021-01066-4)
- [cna GitHub](https://github.com/immunogenomics/cna)

### propeller: testing for differences in cell type proportions in single cell data

- [Phipson et al., 2022](https://doi.org/10.1093/bioinformatics/btac582)
- [propeller (part of speckle package)
  Bioconductor](https://www.bioconductor.org/packages/speckle/)

### gamlss model

### scCODA: Bayesian model for compositional single-cell data analysis

- [Büttner et al., 2021](https://doi.org/10.1038/s41467-021-27150-6)
- [scCODA GitHub](https://github.com/theislab/scCODA)
