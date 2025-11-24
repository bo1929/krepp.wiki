A k-mer-based maximum likelihood tool for estimating distances of reads to genomes and phylogenetic placement, see the preprint [here](https://www.biorxiv.org/content/10.1101/2025.01.20.633730v1).

- [Installing krepp or compiling from source.](#installing-krepp-or-compiling-from-source)
- [Building an index from multiple reference genomes](#building-an-index-from-multiple-reference-genomes)
- [Estimating distances of reads to all reference genomes](#estimating-distances-of-reads-to-all-reference-genomes)
- [Phylogenetic placement of reads on a backbone tree](#phylogenetic-placement-of-reads-on-a-backbone-tree)
- [Practical distance estimation by sketching a file](#practical-distance-estimation-by-sketching-a-file)
- [A toy example for testing](#a-toy-example-for-testing)


### Practical distance estimation by sketching a file

In addition to indexing multiple references together, `krepp` can also create a sketch from a FASTA/Q file for practical analysis with respect to a single reference.
Simply run
```bash
krepp sketch -i $INPUT_FILE -o $SKETCH_PATH --num-threads $NUM_THREADS
```
where `-i` is an URL or a filepath containing reference sequences from which *k*-mers will be extracted, and `-o` is the path that the resulting skecth will be saved in.
A sketch can not be used for phylogenetic placement, but you can efficiently seek query sequences in a sketch to get distance estimates by running
```bash
krepp seek -i $SKETCH_PATH -q $QUERY_FILE --num-threads $NUM_THREADS -o ${QUERY_NAME}.tsv
```

The output is in a tab-separated format with two columns: *i)* the sequence ID and *ii)* the distance estimate.


# Citation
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

# TODO
- Check for duplicate entries in input references.

