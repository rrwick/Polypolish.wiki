Homopolymer-length errors are the most common type of error in long-read-only assemblies, and so Polypolish contains a little bit of extra logic to help with these: some bases are trimmed off the ends of alignments before generating the pileup. This page uses a small example to illustrate how and why this works.

Here is the reference genome in this example, with an 8×T homopolymer in the middle:
<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/alignment_trimming/reference.png" alt="reference" width="70%"></p>

And here is the assembly which contains a deletion, turning the homopolymer into 7×T:
<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/alignment_trimming/draft.png" alt="assembly" width="70%"></p>