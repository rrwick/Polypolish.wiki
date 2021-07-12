## Toy example

For this page, I'll use the following 100-bp reference genome (no errors) with a 20-bp two-copy repeat:
```
GACTGTTCAACGCGATCGCTGTATTCACCAAGGTTCTTCGGCCTTCTTTTTTTCTGCGCTATCTGTATTCACCAAGGTTCTTAACTCGTGTGGAGCTGCG
                  ————————————————————                        ———————————————————— 
                         repeat                                      repeat
```

Here is the draft genome which contains errors (that we aim to fix):
```
GACTGTTCAACGCGATCGCTGTATTCAGCAAGGTTCTTCGGCCTTCTTTTTTCTGCGCTATCTGTATTCACCAAGGTTCTTAACTACGTGTGGAGCTGCG
```

And here are the short reads (error free) which we will use to polish the draft genome:
```
TACTCTGCGC     CTGCGCTATC     TTCAACGCGA     TTCTTCGGCC     TATTCACCAA
CTGTATTCAC     CTCTGCGCTA     CGGCCTTCAC     TCTGTATTCA     CACGTACTCT
AGGTTCTTAA     CCAAGGTTCT     GTATTCACCA     GCTGTATTCA     TTCGGCCTTC
GCTGTATTCA     CGATCGCTGT     CTTAACTCGT     GTTCTTCGGC     TCACCAAGGT
TGGAGCTGCG     TTCTTAACTC     CTGTATTCAC     GGCCTTCACG     CGATCGCTGT
ACGCGATCGC     GTGTGGAGCT     CTTCACGTAC     ATCTGTATTC     CCAAGGTTCT
CGATCGCTGT     CACGTACTCT     GCGCTATCTG     GCCTTCACGT     TCTTAACTCG
TAACTCGTGT     ACCAAGGTTC     ACCAAGGTTC     TCTGTATTCA     CGCTATCTGT
ATTCACCAAG     TTCTTCGGCC     CAACGCGATC     ACCAAGGTTC     ACTGTTCAAC
GCGATCGCTG     CTCTGCGCTA     TGGAGCTGCG     TCGTGTGGAG     TTAACTCGTG
GACTGTTCAA     TCTTAACTCG     TGTATTCACC     CTTCACGTAC     GGTTCTTCGG
CCTTCACGTA     TGGAGCTGCG     AACGCGATCG     TCACCAAGGT     CAAGGTTCTT
CAAGGTTCTT     AGGTTCTTCG     CTGTATTCAC     CACCAAGGTT     GCTATCTGTA
GCGATCGCTG     CGCGATCGCT     GCCTTCACGT     TATTCACCAA     CTGTATTCAC
GATCGCTGTA     CGGCCTTCAC     ACCAAGGTTC     TCGGCCTTCA     TGGAGCTGCG
TCGCTGTATT     ACCAAGGTTC     CTTCACGTAC     CACCAAGGTT     ACCAAGGTTC
TTCTTAACTC     ACCAAGGTTC     GGTTCTTAAC     TTCGGCCTTC     CGCTATCTGT
GCGATCGCTG     GTTCTTAACT     TACTCTGCGC     GCCTTCACGT     AAGGTTCTTA
AGGTTCTTCG     TCGGCCTTCA     TTCACCAAGG     TCACCAAGGT     TTCACCAAGG
GTTCAACGCG     TCTTAACTCG     CTCGTGTGGA     TTCTTCGGCC     ATCTGTATTC
```


## Read alignment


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
