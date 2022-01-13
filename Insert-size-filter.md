Before running Polypolish, you can optionally run the `polypolish_insert_filter.py` script to exclude some alignments based on their insert size. This should reduce the number of excessive alignments, particularly near the edges of repeat sequences, improving Polypolish's ability to fix errors in those regions.



## Requirements and installation

The `polypolish_insert_filter.py` script is stand-alone and written entirely in Python, so all you need is a modern version of Python (3.6 or later) to run it. You can copy it to a directory in your `PATH` variable (e.g. `/usr/local/bin/` or `~/.local/bin/`) for more convenient use.



## Usage

Basic usage:
```bash
polypolish_insert_filter.py --in1 alignments_1.sam --in2 alignments_2.sam --out1 filtered_1.sam --out2 filtered_2.sam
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

Polypolish insert size alignment filter v0.5.0
github.com/rrwick/Polypolish

Inputs:
  --in1 IN1                         Input SAM file (first read in pairs)
  --in2 IN2                         Input SAM file (first second in pairs)

Outputs:
  --out1 OUT1                       Output SAM file (first read in pairs)
  --out2 OUT2                       Output SAM file (first second in pairs)

Settings:
  --orientation {fr,rf,ff,rr,auto}  Expected pair orientation (default: determine automatically)
  --low LOW                         Low percentile threshold (default: 0.1)
  --high HIGH                       High percentile threshold (default: 99.9)

Help:
  -h, --help                        Show this help message and exit
  --version                         Show program's version number and exit
```


## The goal

Insert size filtering aims to use read pairing to remove spurious alignments, i.e. alignments of a read to the wrong instance of a repeat.

Consider this toy example, where read A-1 aligns to three locations (because it's in a repeat) and read A-2 (its pair) aligns to only one location:

<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/insert_size_filter/insert_size_filter_before.png" alt="insert size filter (before)" width="80%"></p>

Based on our expectations of paired-end orientation and insert size, we can assume that the first alignment and last alignment for read A-1 are spurious, and only the middle one should be kept:

<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/insert_size_filter/insert_size_filter_after.png" alt="insert size filter (after)" width="80%"></p>



## How it works

The first thing the script does is figure out the insert size distribution for the read set. It does this by looking exclusively at read pairs which have exactly one alignment per read. It will also automatically determine the [read orientation](https://gatk.broadinstitute.org/hc/en-us/articles/360035531792-Paired-end-or-mate-pair) (typically FR for paired-end reads) if it wasn't specified with the `--orientation` option. The script then sets a low threshold and a high threshold using the insert size distribution. These will be the 0.1st and 99.9th percentiles by default but can be adjusted with the `--low` and `--high` options. These thresholds now define what a 'good' insert size looks like: larger than the low threshold and smaller than the high threshold.

The script then assesses each alignment using this logic:
* If there are no pair alignments, it passes. I.e. if the script can't use read pairs to assess the alignment, it is kept.
* If there is exactly one alignment for this read, it passes. I.e. the script is not going to throw out the only alignment for a read.
* If there are multiple alignments for this read and at least one pair alignment, then the alignment passes if and only if it fits (good insert size and correct orientation) with any of the pair alignments.

Alignments that pass the filter are written unchanged to the output SAM file. Alignments that fail the filter are written with a `ZP:Z:fail` [tag](https://samtools.github.io/hts-specs/SAMtags.pdf). Polypolish will then know to ignore these alignments in its algorithm. Incidentally, you can use this tag yourself if you want to write other alignment filters to run before Polypolish.

You might wonder why the script doesn't simply exclude failed alignments from the output file. This is because SAM files from BWA only contain sequence for one alignment per read (the rest use `*` to save space), so excluding alignments could lead to reads without sequence in the output SAM file, which would cause Polypolish to crash.


## Benefit


<p align="center"><img src="https://github.com/rrwick/Polypolish/wiki/images/insert_size_filter/polypolish_v0.4.3_vs_v0.5.0.png" alt="Polish v0.4.3 vs v0.5.0" width="100%"></p>

This figure compares Polypolish v0.4.3 (no insert size alignment filter) with Polypolish v0.5.0 (with insert size alignment filter) using the data from the [Polypolish manuscript](https://doi.org/10.1101/2021.10.14.464465). Results are shown for Polypolish alone and Polypolish+POLCA (the combination recommended in the manuscript) using both simulated reads (A) and real reads (B), following the same methods used in the manuscript.

The difference is small but positive: for every assembly, Polypolish v0.5.0 produced an equivalent or more accurate sequence than Polypolish v0.4.3.



## Mate-pair read sets

I haven't yet tried this script with [mate-pair](https://sapac.illumina.com/science/technology/next-generation-sequencing/mate-pair-sequencing.html) read sets, because these are uncommon for bacterial genomes. However, insert size filtering should work especially well with mate-pair reads. A large insert size increases the chance that at least one read in each pair has a unique alignment (i.e. decreases the chance that both reads in a pair fall in a repeat). Since mate-pair libraries can have multi-kilobase insert sizes, they should provide a lot of alignment-culling power to the `polypolish_insert_filter.py` script.



## Speed boost

Since the `polypolish_insert_filter.py` script is pure Python, you might be able to get a speed boost using [PyPy](https://www.pypy.org/) or  [Cython](https://cython.org). I tried both approaches and only got a modest improvement, but your milage may vary.

You can run the script with PyPy like this:
```bash
pypy3 polypolish_insert_filter.py
```

Or if you have installed the script to somewhere in your PATH, change the first line in the file to look like this:
```
#!/usr/bin/env pypy3
```

Here are instructions (based on [this Stack Overflow question](https://stackoverflow.com/questions/22507592/making-an-executable-in-cython)) to compile the script to an executable binary with Cython. I'd also recommend doing the compilation in the repo's [`scripts`](https://github.com/rrwick/Polypolish/tree/main/scripts) directory to take advantage of the [Cython pxd file](https://cython.readthedocs.io/en/latest/src/tutorial/pure.html#augmenting-pxd) which will result in a faster executable. You'll also need to change the directory paths and Python version to whatever is appropriate for your system:
```bash
# Directory containing Python.h file:
INCLUDE_DIR=/opt/homebrew/Cellar/python@3.9/3.9.9/Frameworks/Python.framework/Versions/3.9/include/python3.9

# Directory containing libpython*.so or libpython*.dylib file:
LIBRARY_DIR=/opt/homebrew/Cellar/python@3.9/3.9.9/Frameworks/Python.framework/Versions/3.9/lib/python3.9/config-3.9-darwin

# Name of Python library in LIBRARY_DIR (not including 'lib' at start or file extension):
LIBRARY_NAME=python3.9

cython -3 --embed polypolish_insert_filter.py
gcc polypolish_insert_filter.c -I"$INCLUDE_DIR" -L"$LIBRARY_DIR" -l"$LIBRARY_NAME" -o polypolish_insert_filter
rm polypolish_insert_filter.c
```

If this completes successfully, you should have an executable file named `polypolish_insert_filter`.

