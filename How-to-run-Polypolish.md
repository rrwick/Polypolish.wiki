## Quick start

```bash
bwa index draft.fasta
bwa mem -t 16 -a draft.fasta reads_1.fastq.gz > alignments_1.sam
bwa mem -t 16 -a draft.fasta reads_2.fastq.gz > alignments_2.sam
polypolish -a draft.fasta -1 alignments_1.sam -2 alignments_2.sam > polished.fasta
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

Then give the alignments and the draft genome to Polypolish:
```bash
polypolish -a draft.fasta -1 alignments_1.sam -2 alignments_2.sam > polished.fasta
```


## Using unpaired short reads

Polypolish also works with unpaired reads. Just follow the same process as for paired-end reads, but with only one read/alignment file:
```bash
bwa index draft.fasta
bwa mem -t 16 -a draft.fasta reads.fastq.gz > alignments.sam
polypolish -a draft.fasta -1 alignments.sam > polished.fasta
```
