Polypolish runs on macOS and Linux. It requires [Python](https://www.python.org) 3.6 or later. It doesn't require any Python packages (unless you want to run the [automated tests](https://github.com/rrwick/Polypolish/tree/main/test) in which case you'll need [Pytest](https://docs.pytest.org/)).



## Faster performance with PyPy

Since Polypolish is implemented entirely in Python, you can optionally install/run it with [PyPy](https://www.pypy.org) for better performance. I would therefore recommend that you install PyPy before installing Polypolish, if you can.

If you use PyPy, you'll need a version which supports Python 3.6 or later. Check this by running `pypy3 --version`.



## BWA aligner

Polypolish takes SAM files from the [BWA aligner](https://github.com/lh3/bwa) as input, so you will want to have that tool installed. It's easy to build from source (just clone, make and copy the single executable into your path), or else you can use a package manager such as [Homebrew](https://brew.sh/) or [APT](https://en.wikipedia.org/wiki/APT_(software)).

Alternatively, you can use the [Bwa-mem2 tool](https://github.com/bwa-mem2/bwa-mem2) which is a faster implementation of BWA.

Other short-read aligners like [Bowtie 2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) and [minimap2](https://github.com/lh3/minimap2) may work with Polypolish, but I haven't tested this myself.