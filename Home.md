A k-mer-based maximum likelihood tool for estimating distances of reads to genomes and phylogenetic placement, see the preprint [here](https://www.biorxiv.org/content/10.1101/2025.01.20.633730v1).

- [Installing krepp or compiling from source.](#installing-krepp-or-compiling-from-source)
- [Building an index from multiple reference genomes](#building-an-index-from-multiple-reference-genomes)
- [Estimating distances of reads to all reference genomes](#estimating-distances-of-reads-to-all-reference-genomes)
- [Phylogenetic placement of reads on a backbone tree](#phylogenetic-placement-of-reads-on-a-backbone-tree)
- [Practical distance estimation by sketching a file](#practical-distance-estimation-by-sketching-a-file)
- [A toy example for testing](#a-toy-example-for-testing)



### Phylogenetic placement of reads on a backbone tree
In addition to distance estimation, one could place reads on the backbone tree given as input while building the index
```bash
krepp place -i $INDEX_DIR -q $QUERY_FILE --num-threads $NUM_THREADS -o ${QUERY_NAME}.jplace
```
where the output is in `jplace` format (version 3) (see the description [here](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0031009)).
krepp does not report unplaced sequences for compatibility with other common tools. It always places one dummy sequence (named "NaN") at the root with 0 pendant and distal branch lengths as a sanity check.
Some down-stream analysis tools that takes a `jplace` file as the input may not be compatible with root placements (such as [`gappa`](https://github.com/lczech/gappa)), in this case you can simply remove that placement line (e.g., by parsing `jplace` as a JSON file in Python or via bash scripting `grep -v "NaN" ${QUERY_NAME}.jplace | sed -z "s/},\n\t]/}\n\t]/g" > ${QUERY_NAME}-filtered.jplace`).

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

