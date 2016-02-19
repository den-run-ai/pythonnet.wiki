Welcome to the pythonnet troubleshooting wiki on Windows!

If you get errors first things to check:

1. Latest pythonnet is installed from PYPI wheels or built from default develop branch on github:

https://github.com/pythonnet/pythonnet/tree/develop

2. CPython 2.7-3.4 (3.5 is pending merge) installed and is reachable by PATH, PYTHONPATH, PYTHONHOME.

3. .NET 4.0+ is installed.

4. No left-over pythonnet assemblies in CPython folders (Python.Runtime.DLL,clr.pyd).

5. All tests are passing locally.

