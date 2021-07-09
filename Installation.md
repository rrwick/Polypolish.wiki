## Installing with pip

If you prefer to install/manage your software without conda, then you can install Polypolish via [pip](https://pypi.org/project/pip) instead.

You can install Polypolish from a local copy:
```bash
git clone https://github.com/rrwick/Polypolish.git
pip3 install ./Polypolish
polypolish --help
```

Or directly from GitHub:
```bash
pip3 install git+https://github.com/rrwick/Polypolish.git
polypolish --help
```

Note that this will only install Polypolish itself and the Python packages it needs ([Edlib](https://github.com/Martinsos/edlib/tree/master/bindings/python), [NumPy](http://www.numpy.org/) and [SciPy](https://www.scipy.org/)). It will _not_ install the external tools that Polypolish requires. For those, please look at the [[Software requirements]] page.

If one of the above commands works for you, then you're done! If not, read on.




## Local installation

If you are installing Polypolish on a system that isn't yours (e.g. a shared server), you might encounter a permission error when running pip. For example: `Could not install packages due to an EnvironmentError: [Errno 13] Permission denied`. In this case, you might want to consider having an administrator install it for you. This is a good option if other users of the system also need to use Polypolish.

Alternatively, if you just want to install Polypolish for yourself, you can add `--user` to the pip command:
```bash
pip3 install --user git+https://github.com/rrwick/Polypolish.git
```
This will install Polypolish in your home directory (probably `~/.local/`) where special permissions are not required. [More information here.](https://packaging.python.org/tutorials/installing-packages/#installing-to-the-user-site)

To use Polypolish after a local install, your local binary directory (`~/.local/bin`) will need to be in your `PATH` variable. This is a handy thing to set up in general, not just for Polypolish, so I'd recommend adding it if it's not already there. Check out [this page](https://unix.stackexchange.com/questions/26047/how-to-correctly-add-a-path-to-path) for a more in-depth discussion.



## Pip issues

Above, I used the `pip3` command to ensure that the installation is done with Python 3 (as many systems will have both Python 2 and Python 3 installed). However, depending on how your copy of Python 3 is installed, you may not have `pip3` and could get an error like `Command 'pip3' not found`. If this happens to you, try one of the following.


### Use `pip`

It may be that you simply have to use `pip` instead of `pip3`. But do make sure that your pip is for Python 3 and not Python 2 by running `pip --version`. Its output should end with something like `(python 3.6)`.

Your installation command would then look like this:
```bash
pip install git+https://github.com/rrwick/Polypolish.git
```


### Use `python3 -m pip`

If you don't have `pip3` and you can't use `pip` (e.g. because your `pip` is for Python 2), then you can try using the slightly more verbose `python3 -m pip` instead.

Your installation command would then look like this:
```bash
python3 -m pip install git+https://github.com/rrwick/Polypolish.git
```


### Installing pip

If none of the above work for you, you probably don't have pip installed at all. Check out this page for instructions on installing it: [pip.pypa.io/en/stable/installing](https://pip.pypa.io/en/stable/installing).
