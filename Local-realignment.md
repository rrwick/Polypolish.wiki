## What is local realignment?

Most read alignment strategies align each read independently. I.e. a read's alignment doesn't depend on other reads in the read set. However, there can often be multiple ways of aligning reads around indels, and some alignments will make the 'wrong' choice. This is especially common when an indel is near the ends of a read.

For example, consider these alignments, where there is a 4-bp deletion in the reads relative to the reference:
```
   read 5:                                 GTGCGTGTGCGAGGAACCTT
   read 4:                          TACG----TGCGTGTGCGAGGAAC
   read 3:                     GCGACTACG----TGCGTGTGCGA
   read 2:               TACTGTGCGACTACG----TGCGT
   read 1:           CTTTTACTGTGCGACTACGT
           ——————————————————————————————————————————————————————————————
reference: AATTCGTGGACTTTTACTGTGCGACTACGACCATGCGTGTGCGAGGAACCTTAGACTGTCAG
```

Reads 1 and 5 didn't get the alignment quite right, because due to the scoring scheme, a 1-bp mismatch was preferable to a 4-bp deletion. When looking at just read 1 or just read 5, their alignment looks good. It's only when looking at _all_ read alignments together that it becomes clear that there'd a 4-bp deletion and reads 1 and 5 could be aligned better.

Local realignment is the process by which read alignments are adjusted by taking each other into account. In our example, this should yield the follow alignments, where reads 1 and 5 are in agreement with the rest:
```
   read 5:                             G----TGCGTGTGCGAGGAACCTT
   read 4:                          TACG----TGCGTGTGCGAGGAAC
   read 3:                     GCGACTACG----TGCGTGTGCGA
   read 2:               TACTGTGCGACTACG----TGCGT
   read 1:           CTTTTACTGTGCGACTACG----T
           ——————————————————————————————————————————————————————————————
reference: AATTCGTGGACTTTTACTGTGCGACTACGACCATGCGTGTGCGAGGAACCTTAGACTGTCAG
```

The term 'local' in 'local realignment' is a bit confusing. Usually in the context of alignment, 'local' means non-global (e.g. Smith-Waterman vs Needleman-Wunsch), but that's not the case here. Instead, 'local' refers to the fact that the realignment only aims to make small changes to a read's alignment in the same vicinity of the reference (locally). E.g. a local realignment won't move a read to a completely different place on the reference, it can only change the alignment at the place it's already aligned.

You can read more about local realignment at these sites:
* https://genomebiology.biomedcentral.com/articles/10.1186/gb-2010-11-10-r99
* https://github.com/broadinstitute/gatk-docs/blob/master/gatk3-tutorials/(howto)_Perform_local_realignment_around_indels.md
* http://resources.qiagenbioinformatics.com/manuals/clcgenomicsworkbench/700/index.php?manual=Local_realignment.html


## Local realignment before Polypolish

Since Polypolish uses the read pileup to call variants, including indels, local realignment could be beneficial. So if you can locally realign your alignments prior to giving those alignments to Polypolish, you should do so!

However...