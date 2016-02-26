Welcome to the pythonnet troubleshooting wiki on Windows!

If you get errors first things to check:

* Latest pythonnet is installed

Pythonnet consists of 2 DLLs: clr.pyd and Python.Runtime.dll, first DLL is used to embed .NET in CPython with `import clr` statement (similar to Ironpython) and second DLL is used to embed CPython in .NET.

** From PYPI: `pip install pythonnet [--pre]`

** Built from default develop branch on github:

https://github.com/pythonnet/pythonnet/tree/develop

Note that you need to have pip, six, wheel, setuptools installed. Also Windows SDK or Visual Studio (at least free version) need to be installed, since build process locates and uses `msbuild.exe` and `mt.exe`.

*** 1. Build in Visual Studio with UCS2, x86 or x64 and python version flag.

Copy clr.pyd and Python.Runtime.DLL to `PYTHONFOLDER\Lib\site-packages\`

*** 2. Build using cmd: `python.exe ./pythonnet/setup.py bdist_wheel`

And install this wheel using cmd: `pip install ./pythonnet/dist/*.whl`

Where ./ is location of extracted source code and *.whl is name of wheel in dist directory, that depends on python version.

* CPython 2.7-3.4 (3.5 is pending merge) installed and is reachable by PATH, PYTHONPATH, PYTHONHOME.

* .NET 4.0+ is installed.

* No left-over pythonnet assemblies in CPython folders or in GAC for CLR 2/4 (Python.Runtime.DLL,clr.pyd).

* Make sure that all 3 WinForms demos are running fine (`helloform.py, splitter.py, wordpad.py`).

* Make sure that nPython.exe starts up without crashes or exceptions.

* Make sure all Python tests are passing locally `python pythonnet\src\tests\runtests.py`. Note that Python.Test.dll needs to be copied to `PYTHONFOLDER\Lib\site-packages\`. You can also run NUnit tests for embedding CPython in .NET using Python.EmbeddingTest.dll.

* Read this tutorial:

https://pythonnet.github.io/readme.html

* Report wrong result or exception and traceback.

* Report minimal reproducible exception or wrong result.

* When using .NET DLLs from pythonnet, analyze assembly binding errors using Fuslogvw.exe.

* Check stackoverflow, mailing list archive, and past github issues:

http://stackoverflow.com/questions/tagged/python.net

https://mail.python.org/pipermail/pythondotnet

https://github.com/pythonnet/pythonnet/issues


