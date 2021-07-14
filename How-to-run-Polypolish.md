## Quick start

```bash
bwa index draft.fasta
bwa mem -t 16 -a draft.fasta reads_1.fastq.gz > alignments_1.sam
bwa mem -t 16 -a draft.fasta reads_2.fastq.gz > alignments_2.sam
polypolish draft.fasta alignments_1.sam alignments_2.sam > polished.fasta
```


## Using paired-end short reads

Most short-read sets are paired-end, so this will be the most common way to run Polypolish.

In these commands, I will assume your files are named like this:
* `draft.fasta`: the input assembly that you want to polish
* `reads_1.fastq.gz`: short reads (first in pair)
* `reads_2.fastq.gz`: short reads (second in pair)

The first step is to align the reads to your draft genome with BWA:
```bash
bwa index draft.fasta
bwa mem -t 16 -a draft.fasta reads_1.fastq.gz > alignments_1.sam
bwa mem -t 16 -a draft.fasta reads_2.fastq.gz > alignments_2.sam
```

Important things to note here:
* The `-a` option is key! This makes BWA align each read to _all_ possible locations, not just the best location. Polypolish needs this to polish repeat sequences.
* You have to align the two read files separately. I.e. don't align both read files with a single `bwa mem` command. This is because BWA's `-a` option doesn't work with paired-end alignment.

Then give the draft genome and the alignments to Polypolish. It will output information to stderr and the polished assembly to stdout, so redirect its output to a file:
```bash
polypolish draft.fasta alignments_1.sam alignments_2.sam > polished.fasta
```


## Using other types of short reads

Polypolish works with any number of SAM files, so unpaired reads are easy:
```bash
bwa index draft.fasta
bwa mem -t 16 -a draft.fasta reads.fastq.gz > alignments.sam
polypolish draft.fasta alignments.sam > polished.fasta
```

And multiple paired-end read sets work too:
```bash
bwa index draft.fasta
bwa mem -t 16 -a draft.fasta reads_a_1.fastq.gz > alignments_a_1.sam
bwa mem -t 16 -a draft.fasta reads_a_2.fastq.gz > alignments_a_2.sam
bwa mem -t 16 -a draft.fasta reads_b_1.fastq.gz > alignments_b_1.sam
bwa mem -t 16 -a draft.fasta reads_b_2.fastq.gz > alignments_b_2.sam
polypolish draft.fasta alignments_*.sam > polished.fasta
```


## Help text

If you run `polypolish --help`, you will see this:
```
usage: polypolish [-m MAX_ERRORS] [-d MIN_DEPTH] [-f MIN_FRACTION] [--debug DEBUG] [-h]
                  [--version]
                  assembly sam [sam ...]

  _____        _                       _  _       _     
 |  __ \      | |                     | |(_)     | |    
 | |__) |___  | | _   _  _ __    ___  | | _  ___ | |__  
 |  ___// _ \ | || | | || '_ \  / _ \ | || |/ __|| '_ \ 
 | |   | (_) || || |_| || |_) || (_) || || |\__ \| | | |
 |_|    \___/ |_| \__, || .__/  \___/ |_||_||___/|_| |_|
                   __/ || |                             
                  |___/ |_|                             

Polypolish: a tool for polishing a long-read assembly with short reads

Inputs:
  assembly                       Assembly to polish (FASTA format)
  sam                            Input short read alignments (SAM format, one or more files)

Settings:
  -m MAX_ERRORS, --max_errors MAX_ERRORS
                                 Ignore alignments with more than this number of mismatches and
                                 indels (default: 10)
  -d MIN_DEPTH, --min_depth MIN_DEPTH
                                 A base must occur at least this many times in the pileup to be
                                 considered valid (default: 5)
  -f MIN_FRACTION, --min_fraction MIN_FRACTION
                                 A base must make up at least this fraction of the pileup to be
                                 considered valid (default: 0.5)
  --debug DEBUG                  Optional file in which to store per-base information for
                                 debugging purposes

Help:
  -h, --help                     Show this help message and exit
  --version                      Show program's version number and exit
```
