krepp is a k-mer-based maximum likelihood tool for estimating distances of reads to genomes and phylogenetic placement.

## Overview
Similar to many other sequence analysis tools, krepp comprises two main stage: indexing and querying.
You can index a set of reference genomes using the `krepp index` subcommand, and then use an index to perform queries: distance calculation from reads to genomes (`krepp dist`) or phylogenetic/taxonomic placement (`krepp place`).

You can start by installing the tool or compiling from the source as described in [Installation](Installation).

- [Installing krepp or compiling from source.](#installing-krepp-or-compiling-from-source)
- [Building an index from multiple reference genomes](#building-an-index-from-multiple-reference-genomes)
- [Estimating distances of reads to all reference genomes](#estimating-distances-of-reads-to-all-reference-genomes)
- [Phylogenetic placement of reads on a backbone tree](#phylogenetic-placement-of-reads-on-a-backbone-tree)
- [Practical distance estimation by sketching a file](#practical-distance-estimation-by-sketching-a-file)
- [A toy example for testing](#a-toy-example-for-testing)


# Citation
See the preprint [here](https://www.biorxiv.org/content/10.1101/2025.01.20.633730v1).
You can use the following BibTeX entry to cite krepp:
```bibtex
@misc{sapci_k-mer-based_2025,
	title = {A k-mer-based maximum likelihood method for estimating distances of reads to genomes enables genome-wide phylogenetic placement.},
	copyright = {2025, Posted by Cold Spring Harbor Laboratory. The copyright holder for this pre-print is the author. All rights reserved. The material may not be redistributed, re-used or adapted without the author's permission.},
	url = {https://www.biorxiv.org/content/10.1101/2025.01.20.633730v1},
	doi = {10.1101/2025.01.20.633730},
	language = {en},
	urldate = {2025-01-27},
	publisher = {bioRxiv},
	author = {Sapci, Ali Osman Berk and Mirarab, Siavash},
	month = jan,
	year = {2025},
	note = {Pages: 2025.01.20.633730
Section: New Results},
}
```
