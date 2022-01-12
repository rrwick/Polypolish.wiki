Polypolish runs on macOS and Linux. It is coded in [Rust](https://www.rust-lang.org/), so you'll need to install Rust if you want to build Polypolish from source. However, many users can simply download pre-built binaries for their OS and will therefore not need Rust installed (see [[Installation]] for more detail).

Polypolish also comes with an optional (but recommended) [[insert size filter]] script named `polypolish_insert_filter.py`, which requires Python 3.6 or later.



## BWA aligner

Polypolish takes SAM files from the [BWA aligner](https://github.com/lh3/bwa) as input, so you will want to have that tool installed. It's easy to build from source (just clone, make and copy the single executable into your path), or else you can use a package manager such as [Homebrew](https://brew.sh/) or [APT](https://en.wikipedia.org/wiki/APT_(software)).

Alternatively, you can use the [Bwa-mem2 tool](https://github.com/bwa-mem2/bwa-mem2) which is a faster implementation of BWA. [Bowtie 2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) should also work, though I've tested it less. Other short-read aligners like [minimap2](https://github.com/lh3/minimap2) may work with Polypolish, but I haven't tested them myself. Read more about alternative aligners on the [[FAQ and miscellaneous tips]] page.