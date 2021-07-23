## Can I align my paired-end reads in a single BWA-MEM command?

The [[How to run Polypolish]] page instructs you to align paired-end reads into separate SAM files like this:
```bash
bwa mem -t 16 -a draft.fasta reads_1.fastq.gz > alignments_1.sam
bwa mem -t 16 -a draft.fasta reads_2.fastq.gz > alignments_2.sam
```

You might be tempted to combine those into a single command:
```bash
bwa mem -t 16 -a draft.fasta reads_1.fastq.gz reads_2.fastq.gz > alignments.sam
```
**DON'T DO THIS!** While that BWA-MEM command will run successfully, it will _not_ make a SAM file appropriate for use with Polypolish. BWA-MEM's `-a` option (which Polypolish relies on to polish repeat regions) has no effect when used on paired read files, so the combined command will only have a single alignment for each read.



## Does the order of alignments in the SAM file matter?

Yes, it can matter! Polypolish assumes that all of the alignments for each read are grouped together on adjacent lines in the SAM file. This is how BWA-MEM outputs its SAM files, so it shouldn't be a problem. But if you've sorted your alignments using `samtools sort`, they may not work with Polypolish.

When BWA-MEM is run in all-alignments mode (using the `-a` option, as you should do for Polypolish alignments), it does not include the read sequence on every line. The primary alignment for each read will contain the sequence, but secondary alignments will only contain a `*` to save space. If the alignments for each read are not grouped together, Polypolish will be unable to get the read sequence for secondary alignments and will quit with an error like this:
```
Error: no alignments for read NS500764:85:H3J5TBGXF:2:12111:13314:18114 contain sequence
```

If your SAM files have gotten out of order, you can use the samtools 'sort by read name' option (`-n`) to make them compatible with Polypolish:
```
samtools sort -n -O sam alignments.sam > alignments_sorted.sam
```

Assuming your SAM file(s) meet the above requirement (all alignments for each read are grouped on adjacent lines), then the order of the SAM file does _not_ matter. E.g. if you reversed the order of lines in your SAM file with [`tac`](https://www.gnu.org/software/coreutils/manual/html_node/tac-invocation.html), Polypolish will still run and it will produce identical output.


