Welcome to the helios-core wiki!

## Compiling on windows:

You need m2w64 and libpython to compile it.
```bash
conda install -c anaconda libpython
conda install -c msys2 m2w64-toolchain
```

Create a file named `setup.cfg` with content:
```bash
[build]
compiler=mingw32
```

You can now use `pip install ./` or compile distribs: 
```bash
python setup.py sdist bdist_wheel
```

Creating a build environment using:
```
conda create -n buildpy36 -c default -c anaconda -c msys2 python=3.6 numpy libp
ython m2w64-toolchain 
```

change `python=3.6` and `buildpy36` to the version of python you would like to use.