## Toy example

For this page, I'll use the following 100-bp reference genome (no errors) with a 20-bp two-copy repeat:
<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/toy_example/reference.png" alt="reference" width="50%"></p>

Here is the draft genome which contains errors (that we aim to fix):
<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/toy_example/draft.png" alt="draft" width="50%"></p>

And here are the short reads (error free) which we will use to polish the draft genome:
<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/toy_example/reads.png" alt="reads" width="35%"></p>


## Read alignment

### One alignment per read (the wrong way)

Aligning reads in the normal way involves putting each read in its single best position. If there are multiple equally good positions, then one is chosen at random. This strategy would result in alignments that look like this:
<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/toy_example/alignments_one.png" alt="read alignments (one per read)" width="50%"></p>

This illustrates the problem with that alignment strategy: the error in the first copy of the repeat has caused in reads from that part of the genome to align to the second copy of the repeat. This has left no reads aligning over the error.

### All alignments for each read (the right way)

If we instead align each read to _all_ possible locations, we get alignments that look like this:
<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/toy_example/alignments_all.png" alt="read alignments (all per read)" width="50%"></p>

I've coloured the reads which align to multiple locations in red. Now we have reads aligning over the error in the repeat, and this is the kind of alignment that Polypolish was built to take.



## Building a pileup

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.



## Identifying valid alternatives

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.


## Fixing errors

Polypolish will change positions in the draft genome where both of the following are true:
* there is one and only one valid read sequence
* that read sequence differs from the assembly sequence

For positions with no valid read sequences (e.g. due to low read depth), Polypolish has no information with which to change things and will therefore make no changes. For positions with multiple valid read sequences (most common in a repeat), then Polypolish will make no changes because it doesn't know which of the alternative read sequences to use.

Since Polypolish only makes a change when that change is strongly indicated, it is unlikely to _introduce_ an error into the draft genome. So you can be reasonably sure that the output of Polypolish is no worse than the input. It is a 'do no harm' polishing strategy (a term I learned from [this paper](https://www.biorxiv.org/content/10.1101/2021.07.02.450803v1)).
