Welcome to the pythonnet troubleshooting wiki on Windows!

If you get errors first things to check:

1. Latest pythonnet is installed from PYPI wheels or built from default develop branch on github:

https://github.com/pythonnet/pythonnet/tree/develop

2. CPython 2.7-3.4 (3.5 is pending merge) installed and is reachable by PATH, PYTHONPATH, PYTHONHOME.

3. .NET 4.0+ is installed.

4. No left-over pythonnet assemblies in CPython folders (Python.Runtime.DLL,clr.pyd).

5. Make sure that all 3 WinForms demos are running fine (`helloform.py, splitter.py, wordpad.py`).

6. Make sure all Python tests are passing locally `python pythonnet\src\tests\runtests.py`.

7. Read this tutorial:

https://pythonnet.github.io/readme.html

8. Report wrong result or exception and traceback.

9. Report minimal reproducible exception or wrong result.

10. Check stackoverflow, mailing list archive, and past github issues:

http://stackoverflow.com/questions/tagged/python.net

https://mail.python.org/pipermail/pythondotnet

https://github.com/pythonnet/pythonnet/issues


