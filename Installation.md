## Installing with pip

The main way to install Polypolish is via [pip](https://pypi.org/project/pip).

You can install Polypolish from a local copy:
```bash
git clone https://github.com/rrwick/Polypolish.git
python3 -m pip install ./Polypolish
polypolish --help
```

Or directly from GitHub:
```bash
python3 -m pip install git+https://github.com/rrwick/Polypolish.git
polypolish --help
```

If you would like to install Polypolish with [PyPy](https://www.pypy.org) (recommended if you can, see [[software requirements]]), then replace `python3` with `pypy3` in those commands.

The above commands work for you, then you're done! If not, read on.



## Installing pip

Hopefully your instance of Python already has the `pip` module installed. But if it doesn't, you might see an error that says `No module named pip`. If so, check out this page for instructions on installing pip: [pip.pypa.io/en/stable/installing](https://pip.pypa.io/en/stable/installing).



## Local installation

If you are installing Polypolish on a system that isn't yours (e.g. a shared server), you might encounter a permission error when running pip. For example: `Could not install packages due to an EnvironmentError: [Errno 13] Permission denied`. In this case, you might want to consider having an administrator install it for you. This is a good option if other users of the system also need to use Polypolish.

Alternatively, if you just want to install Polypolish for yourself, you can add `--user` to the pip command:
```bash
python3 -m pip install --user git+https://github.com/rrwick/Polypolish.git
```
This will install Polypolish in your home directory (probably `~/.local/`) where special permissions are not required. [More information here.](https://packaging.python.org/tutorials/installing-packages/#installing-to-the-user-site)

To use Polypolish after a local install, your local binary directory (`~/.local/bin`) will need to be in your `PATH` variable. This is a handy thing to set up in general, not just for Polypolish, so I'd recommend adding it if it's not already there. Check out [this page](https://unix.stackexchange.com/questions/26047/how-to-correctly-add-a-path-to-path) for a more in-depth discussion.



## Running Polypolish without installation

Polypolish can also be run directly from its repository by using the `polypolish-runner.py` script, no installation required:

```bash
git clone https://github.com/rrwick/Polypolish.git
Polypolish/polypolish-runner.py --help
```

This can be a nice option if you're having issues with the installation or if you just want to try Polypolish before installing.