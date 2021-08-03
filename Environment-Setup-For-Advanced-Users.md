# Pin your dependencies	

```
python -m pip freeze > requirements.txt
```

# Create a virtual environment

Python 3 should have this installed already

If not:
`pip install virtualenv`

Create a project directory
Change into the project directory
Run 
`python -m venv <name_of_virtualenv>`

In order to use this environment’s packages/resources in isolation, you need to “activate” it. To do this, just run the following:

```
$ source <name_of_virtualenv>/bin/activate
(env) $
```

To deactivate:

```
(env) $ deactivate
```

Example:

```
MINGW64 /d/Documents/
$ python -m venv venv

MINGW64 /d/Documents/
$ ls
venv/

MINGW64 /d/Documents/
$ cd venv/

MINGW64 /d/Documents/venv
$ ls
Include/  Lib/  Scripts/  pyvenv.cfg

MINGW64 /d/Documents/venv
$ cd Scripts/

MINGW64 /d/Documents/venv/Scripts
$ ls
Activate.ps1            _sqlite3.pyd*             pip3.6.exe*
_asyncio.pyd*           _ssl.pyd*                 pip3.exe*
_bz2.pyd*               _testbuffer.pyd*          pyexpat.pyd*
_ctypes.pyd*            _testcapi.pyd*            python.exe*
_ctypes_test.pyd*       _testconsole.pyd*         python3.dll*
_decimal.pyd*           _testimportmultiple.pyd*  python36.dll*
_distutils_findvs.pyd*  _testmultiphase.pyd*      pythonw.exe*
_elementtree.pyd*       _tkinter.pyd*             select.pyd*
_hashlib.pyd*           activate                  sqlite3.dll*
_lzma.pyd*              activate.bat              tcl86t.dll*
_msi.pyd*               deactivate.bat            tk86t.dll*
_multiprocessing.pyd*   easy_install-3.6.exe*     unicodedata.pyd*
_overlapped.pyd*        easy_install.exe*         vcruntime140.dll*
_socket.pyd*            pip.exe*                  winsound.pyd*

MINGW64 /d/Documents/venv/Scripts
$ source activate
(venv)
MINGW64 /d/Documents/venv/Scripts
$ cd ../../
(venv)
MINGW64 /d/Documents/

```