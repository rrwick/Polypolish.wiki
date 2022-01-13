The `polypolish_human_readable.py` script (in the repo's [`scripts`](https://github.com/rrwick/Polypolish/tree/main/scripts) directory) can help you to manually inspect polishing results.

It takes two assemblies (e.g. pre-polishing and post-polishing) as input, aligns them and then produces a human-readable output showing regions of the alignment where there are differences. It can compare any two assemblies (i.e. they doesn't have to be pre/post Polypolish) as long as the two assemblies have the same contigs in the same order.



## Requirements and installation

The `polypolish_human_readable.py` script is stand-alone and depends on only one Python package: [edlib](https://github.com/Martinsos/edlib/tree/master/bindings/python). So all you need is a modern version of Python (3.6 or later) with edlib installed:
```bash
pip3 install edlib
```

You can copy the script to a directory in your `PATH` variable (e.g. `/usr/local/bin/` or `~/.local/bin/`) for more convenient use.



## Usage

Basic usage:
```bash
polypolish_human_readable.py unpolished.fasta polished.fasta > result.txt
```

Full help text:
```
  _____        _                       _  _       _     
 |  __ \      | |                     | |(_)     | |    
 | |__) |___  | | _   _  _ __    ___  | | _  ___ | |__  
 |  ___// _ \ | || | | || '_ \  / _ \ | || |/ __|| '_ \ 
 | |   | (_) || || |_| || |_) || (_) || || |\__ \| | | |
 |_|    \___/ |_| \__, || .__/  \___/ |_||_||___/|_| |_|
                   __/ || |                             
                  |___/ |_|                             

Polypolish human readable v0.5.0
github.com/rrwick/Polypolish

Inputs:
  before             Assembly before polishing
  after              Assembly after polishing

Settings:
  --padding PADDING  Bases of additional sequence to show before/after each change (default: 15)
  --merge MERGE      Changes this close are merged together in the output (default: 30)

Help:
  -h, --help         Show this help message and exit
  --version          Show program's version number and exit
```



## Sample output

```
before_polishing 1193-1222: GGTTTGTAGCAAAAA-CTAAGCCCACCAAGA
 after_polishing 1193-1223: GGTTTGTAGCAAAAAACTAAGCCCACCAAGA
                                           *               

before_polishing 1247-1276: TTTTTTATTCAAAAA-GAAAGCCCTCTTCAA
 after_polishing 1248-1278: TTTTTTATTCAAAAAAGAAAGCCCTCTTCAA
                                           *               

before_polishing 1650-1679: AATAAAGTCTTTTTT-GTTCTCTCTATTAAA
 after_polishing 1652-1682: AATAAAGTCTTTTTTTGTTCTCTCTATTAAA
                                           *               

before_polishing 1733-1979: AAAGTACGAAGGATTTTATTCTGCATAAGATCATGATTGACCATGTTTAGGATGGAAGATGACAGAGTCATATGTAAACAAAGAAGAAATCATCTCTTTAGCAAAGAATGCTGCATTGGAGTTGGAAGATGCCCACGTGGAAGAGTTCGTAACATCTATGAATGACGTCATTGCTTTAATGCAGGAAGTAATCGCGATAGATATTTCGGATATCATTCTTGAAGCTACAGTGCATCATTTCGTTGGT
 after_polishing 1736-1828: AAAGTACGAAGGATT--ATT--GC-T----T--T-A---A---TG-----------------CAG-G--A-A-GTAA------------TC---------GC---GA-T-----A--G-A-T---A---T-------T-------T-CG----------GA-T-A--TCATT-CTT----G-A--A-G----C----TA-------C--A----------G----T---G--CATCATTTCGTTGGT
                                           **   **  * **** ** * *** ***  *****************   * ** * *    ************  *********  ***  * ***** ** * * *** *** ******* ******* *  **********  * * **     *   **** * ** * **** ****  ******* ** ********** **** *** **               

before_polishing 3787-3816: TGCGCTGTAGAGGGG-ATGTCGCTTTATTTA
 after_polishing 3635-3665: TGCGCTGTAGAGGGGGATGTCGCTTTATTTA
                                           *                   

before_polishing 6434-6463: AGAGGAGGAACGGGG-AGCTTGGCAGCCGCT
 after_polishing 6284-6314: AGAGGAGGAACGGGGGAGCTTGGCAGCCGCT
                                           *               
```

As you can see, most of the regions of difference in this example are single changes in homopolymer length – exactly the sort of change one would expect to see after polishing a long-read assembly with short reads.

However, one region (position 1733-1979 in the before-polishing sequence) contains far more differences. This could indicate that the before-polishing sequence was poorly assembled in that region, or maybe that something has gone wrong with the polishing. E.g. maybe the long reads used to generate the assembly and the short reads used to polish disagree at that locus. Either way, it's a region of interest and the sort of thing this human-readable file can help you to identify.