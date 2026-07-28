Before running `polypolish polish`, you can (and probably should) run `polypolish filter` to exclude some alignments based on their insert size. This should reduce the number of excessive alignments, particularly near the edges of repeat sequences, improving Polypolish's ability to fix errors in those regions.



## The goal

Insert-size filtering aims to use read pairing to remove spurious alignments, i.e. alignments of a read to the wrong instance of a repeat.

Consider this toy example, where read A-1 aligns to three locations (because it's in a repeat) and read A-2 (its pair) aligns to only one location:

<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/insert_size_filter/insert_size_filter_before.png" alt="insert size filter (before)" width="80%"></p>

Based on our expectations of paired-end orientation and insert size, we can assume that the first alignment and last alignment for read A-1 are spurious, and only the middle one should be kept:

<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/insert_size_filter/insert_size_filter_after.png" alt="insert size filter (after)" width="80%"></p>



## How it works

The first thing `polypolish filter` does is figure out the insert size distribution for the read set. It does this by looking exclusively at read pairs which have exactly one alignment per read. It will also automatically determine the [read orientation](https://gatk.broadinstitute.org/hc/en-us/articles/360035531792-Paired-end-or-mate-pair) (typically FR for paired-end reads) if it wasn't specified with the `--orientation` option. `polypolish filter` then sets a low threshold and a high threshold using the insert size distribution. These will be the 0.1st and 99.9th percentiles by default but can be adjusted with the `--low` and `--high` options. These thresholds now define what a 'good' insert size looks like: greater than or equal to the low threshold and less than or equal to the high threshold.

The filter automatically recognises three read-name styles: identical names in both files, `/1` and `/2` suffixes, or `.1` and `.2` suffixes. It will quit with an error if no reads pair up, or print a warning if fewer than half of the reads in either file have a matching pair.

`polypolish filter` then assesses each alignment using this logic:
* If there are no pair alignments, it passes. I.e. if `polypolish filter` can't use read pairs to assess the alignment, it is kept.
* If there is exactly one alignment for this read, it passes. I.e. `polypolish filter` is not going to throw out the only alignment for a read.
* If there are multiple alignments for this read and at least one pair alignment, then the alignment passes if and only if it fits (good insert size and correct orientation) with any of the pair alignments.

Alignments that pass the filter are written unchanged to the output SAM file. Alignments that fail the filter are written with a `ZP:Z:fail` [tag](https://samtools.github.io/hts-specs/SAMtags.pdf). Polypolish will then know to ignore these alignments in its algorithm. Incidentally, you can use this tag yourself if you want to write other alignment filters to run before Polypolish.

You might wonder why `polypolish filter` doesn't simply exclude failed alignments from the output file. This is because SAM files from BWA only contain sequence for one alignment per read (the rest use `*` to save space), so excluding alignments could lead to reads without sequence in the output SAM file, which would cause Polypolish to crash.


## Benefit


<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/insert_size_filter/polypolish_v0.4.3_vs_v0.5.0.png" alt="Polish v0.4.3 vs v0.5.0" width="100%"></p>

This figure compares Polypolish v0.4.3 (no insert size alignment filter) with Polypolish v0.5.0 (with insert size alignment filter) using the data from the [Polypolish manuscript](https://doi.org/10.1101/2021.10.14.464465). Results are shown for Polypolish alone and Polypolish+POLCA (the combination recommended in the manuscript) using both simulated reads **(A)** and real reads **(B)**, following the same methods used in the manuscript.

The difference is small but positive: for every assembly, Polypolish v0.5.0 produced an equivalent or more accurate sequence than Polypolish v0.4.3.



## Mate-pair read sets

I haven't yet tried `polypolish filter` with [mate-pair](https://sapac.illumina.com/science/technology/next-generation-sequencing/mate-pair-sequencing.html) read sets, because these are uncommon for bacterial genomes. However, insert-size filtering should work especially well with mate-pair reads. A large insert size increases the chance that at least one read in each pair has a unique alignment (i.e. decreases the chance that both reads in a pair fall in a repeat). Since mate-pair libraries can have multi-kilobase insert sizes, they should provide a lot of alignment-culling power to `polypolish filter`.
