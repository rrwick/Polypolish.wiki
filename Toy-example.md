For this page, I'll use the following 100-bp reference genome (no errors) with a 20-bp two-copy repeat:
<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/toy_example/reference.png" alt="reference" width="70%"></p>

Here is the assembly genome which contains errors (that we aim to fix):
<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/toy_example/draft.png" alt="assembly" width="70%"></p>

And here are some error-free short reads which we will use to polish the assembly:
<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/toy_example/reads.png" alt="reads" width="45%"></p>



## Read alignment

### One alignment per read (the wrong way)

Aligning reads in the normal way involves putting each read in its single best position. If there are multiple equally good positions, then one is chosen at random. This strategy would result in alignments that look like this:
<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/toy_example/alignments_one.png" alt="read alignments (one per read)" width="70%"></p>

This illustrates the problem with that alignment strategy: the error in the first copy of the repeat has caused in reads from that part of the genome to align to the second copy of the repeat. This has left no reads aligning over the error.

### All alignments for each read (the right way)

If we instead align each read to _all_ possible locations, we get alignments that look like this:
<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/toy_example/alignments_all.png" alt="read alignments (all per read)" width="70%"></p>

I've coloured the reads which align to multiple locations in red. Now we have reads aligning over the error in the repeat, and this is the kind of alignment that Polypolish was built to take.



## Building a pileup

Polypolish now tallies up the read bases at each position of the assembly to make a pileup like this:
<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/toy_example/pileup.png" alt="pileup" width="70%"></p>

Some things to note:
* Each base of the assembly usually corresponds to a single base from the reads. However, a deletion in the reads relative to the assembly results in no base (shown as `-`) and an insertion in the reads relative to the assembly results in multiple bases at one position (a squished `CT` in this example).
* The shaded green area represents the read depth at each position of the assembly. In non-repetitive regions (where reads align to only one position), the read depth is equivalent to the number of alignments. But for repetitive regions, the read depth is less than the number of alignments. This is because reads with multiple alignments only contribute fractional depth to each of their locations. E.g. when a read aligns to two possible places, it adds 0.5 depth to each of those places.
* The dotted red line represents the threshold depth (used in the next step). Polypolish sets this at each position to either 5 (adjustable with `--min_depth`) or half the read depth (adjustable with `--min_fraction`), whichever is larger.
* You might notice that the pileup seems to be missing some bases which were in the alignment. E.g. a few reads aligned all the way to the end of the assembly, but in the pileup there are two bases at the end with no reads. This is due to Polypolish's [[alignment trimming]] logic.


## Fixing errors

At each position of the assembly, a valid sequence is one which occurs more times than the threshold depth.

Polypolish will change positions in the assembly genome where both of the following are true:
* there is one and only one valid sequence
* that valid sequence differs from the assembly sequence

For positions with no valid sequences (e.g. due to low read depth), Polypolish has no information with which to change things and will therefore make no changes. In our example, this has happened at a few positions, mostly at the start/end of the assembly. For positions with multiple valid read sequences, then Polypolish will make no changes because it doesn't know which of the alternative read sequences to use. This hasn't occurred in our example here – it would be most common when the sequence has an inexact repeat (which the example sequence doesn't have).

In our example, changes occur at three positions:
<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/toy_example/fixes.png" alt="fixes" width="70%"></p>

These changes correspond to the three errors in the assembly, so the resulting genome is error free!

Since Polypolish only makes a change when that change is strongly indicated, it is unlikely to _introduce_ an error into the assembly genome. So you can be reasonably sure that the output of Polypolish is no worse than the input. It is a 'do no harm' polishing strategy (a term I learned from [this paper](https://www.biorxiv.org/content/10.1101/2021.07.02.450803v1)).
