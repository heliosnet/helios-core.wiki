Welcome to the helios-core wiki!

## Compiling on windows:

```bash
conda install -c msys2 m2w64-toolchain
```

Create a file named `setup.cfg` with content:
```bash
[build]
compiler=mingw32
```