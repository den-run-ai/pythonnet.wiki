Welcome to the pythonnet troubleshooting wiki on Windows!

If you get errors first things to check:

* Latest pythonnet is installed from PYPI wheels or built from default develop branch on github with UCS2, corresponding correct architecture and python version flag:

https://github.com/pythonnet/pythonnet/tree/develop

* CPython 2.7-3.4 (3.5 is pending merge) installed and is reachable by PATH, PYTHONPATH, PYTHONHOME.

* .NET 4.0+ is installed.

* No left-over pythonnet assemblies in CPython folders or in GAC for CLR 2/4 (Python.Runtime.DLL,clr.pyd).

* Make sure that all 3 WinForms demos are running fine (`helloform.py, splitter.py, wordpad.py`).

* Make sure all Python tests are passing locally `python pythonnet\src\tests\runtests.py`.

* Read this tutorial:

https://pythonnet.github.io/readme.html

* Report wrong result or exception and traceback.

* Report minimal reproducible exception or wrong result.

* When using .NET DLLs from pythonnet, analyze assembly binding errors using Fuslogvw.exe.

* Check stackoverflow, mailing list archive, and past github issues:

http://stackoverflow.com/questions/tagged/python.net

https://mail.python.org/pipermail/pythondotnet

https://github.com/pythonnet/pythonnet/issues


