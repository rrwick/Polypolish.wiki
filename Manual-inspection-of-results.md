The `polypolish_human_readable.py` script (in the repo's [`scripts`](https://github.com/rrwick/Polypolish/tree/main/scripts) directory) can help you to manually inspect polishing results.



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