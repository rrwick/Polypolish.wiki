## Quick start

```bash
bwa index draft.fasta
bwa mem -t 16 -a draft.fasta reads_1.fastq.gz > reads_1.sam
bwa mem -t 16 -a draft.fasta reads_2.fastq.gz > reads_2.sam
polypolish -a draft.fasta -1 reads_1.sam -2 reads_2.sam > polished.fasta
```


## Using paired-end short reads

Most short-read sets are paired-end, so this will be the most common way to run Polypolish.

In these commands, I will assume your files are named like this:

The first step is to align the reads to your draft genome with BWA:
```bash
bwa index draft.fasta
bwa mem -t 16 -a draft.fasta reads_1.fastq.gz > reads_1.sam
bwa mem -t 16 -a draft.fasta reads_2.fastq.gz > reads_2.sam
```


## Using unpaired short reads

