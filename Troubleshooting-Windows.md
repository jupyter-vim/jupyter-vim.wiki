If jupyter-vim does not seem to work, read the `Check:` part of each point.

That way, you can see which component is failing: (Python | Vim | Vim-python | Vim-packages | Jupyter-vim).

# Contents

- [Install Python (3) (64 bits)](#Install-Python-3-64-bits)
- [Install Vim (8.2) (64 bits)](#Install-Vim-64-bits)
- [Install latest jupyter-console](#Install-latest-jupyter-console)
- [Install latest jupyter-vim](#Install-latest-jupyter-vim)
- [Connect](#Connect)
- [Show](#Show)


# Install Python (3) (64 bits)

__Important:__ Install the __64 bits__ version (with `amd64` in filename)

1. Download python installer for windows. You can find it on [python.org release page]().
2. Select your version (3.7 as 2019) and select the `Windows x86-64 executable installer`.
3. Some `python-3.7.6-amd64.exe` on your computer ? Double-click on it, follow instructions and install it in your desired folder. We will call it `python_folder`. In this examples: `python_path` = `C:\Users\tin\Program\Anaconda`. You can install it wherever you want as long as it has the executable permissions
4. In the installation process (or after) add `python_folder` to `PATH` and `PYTHON_HOME` environment variable.


## Python: Check Environment variables
<img  align="left" width=20% src="images/windows_python_1.png">

__Open__ config: `Win-S` (Searh) + `path` <br>
__Click__ on edit system environment variables <br>

<img  align="left" width=20% src="images/windows_python_2.png">

__Click__ on environment variables <br>

<img  align="right" width=50% src="images/windows_python_3.png">

__Admire__ that `PYTHONHOME` is set to `python_dir` <br>
__Admire__ that `PATH` contains `python_dir` <br>
__Cry__ otherwise (or set those)

<hr width="100%">


## Python: DoubleCheck Environment variables

<img  align="left" width=20% src="images/windows_cmd_1.png">

__Launch:__ cmd: `Win+R` (Run) + `cmd` + Enter <br>

<img  align="left" width=30% src="images/windows_python_5.png">

__Find:__ python executable: `where python` -> `ptyhon_dir` <br>
__Find:__ jupyter-console executable: `where jupyter-console` -> some dir in `python_dir` __AND__ in `PATH`  <br>

<img  align="left" width=40% src="images/windows_python_6.png">

__Execute:__ `jupyter-console --kernel python` <br>
__Get:__ python executable path (for the third time) and arhitecture (should be 64 bit):
```python
import sys
sys.version
sys.executable
```

<hr width="100%">


# Install Vim (64 bits)

__Important:__ Install the 64 bit version of (`gvim` | `nvim`)

1. Download vim installer from [vim-win32-installer releases at github](https://github.com/vim/vim-win32-installer/releases) (safer to ensure the last version and a 64 bit version)
2. Choose the 64 bits installer (like `gvim_8.2.0065_x64.exe`)

__Check:__
1. Vim is 64 bits ? In Vim: `:echo has('win64')` -> 1
2. Vim was compiled with python3 support ? In Vim: `:echo has('python3')` -> 1
3. Vim can find python ? In Vim: `:py3 print('Ok up to here')` -> `OK up to here`
4. Vim is finding the "good" python (i.e. the one with jupyter package installed) ? In Vim: `:py3 import sys; print(sys.prefix)` -> `C:\Users\tin\Program\Anaconda` (i.e. my `python_path`)

As example, this Vim `:version`: see the __64-bit__ (I'm not insisting ...) and the __python3/dyn__
<p align="center">
  <img width="460" src="images/windows_vim_1.png">
</p>

<hr width="100%">

# Install latest jupyter-console

More details on [ReadTheDoc](https://jupyter-console.readthedocs.io/en/latest/), but basically:
```
pip install jupyter-console
```

__Check:__ In console (`Win-R + cmd + Enter`): `jupyter console --kernel python`

<hr width="100%">

# Install latest jupyter-vim

More details on [Readme.md](https://github.com/jupyter-vim/jupyter-vim/blob/master/README.md), but basically:
```
mkdir -p %USERPROFILE%\vimfiles\pack\git-plugins\start
git clone --depth 1 https://github.com/jupyter-vim/jupyter-vim.git %USERPROFILE%\vimfiles\pack\git-plugins\start\jupyter-vim
```

__Check:__ In Vim: `:echo g:loaded_jupyter_vim` -> 1

<hr width="100%">

# Connect

1. Run `jupyter-console` in a console (or `jupyter-qtconsole` in its own window or `jupyter-notebook` in internet browser)
2. Open a __python file__ in Vim. The `filetype` must be `python` otherwise the maps and commands will not be defined (let's call that lazy loading).
3. In Vim: `:JupyterConnect` then press `<Space>` then `<Tab>` to see if you `connection file`'s id is completed. If not, press `<Enter>` and `jupyter-client` python module will search it for you.
4. In Vim, with cursor on a python line of code press `<localleader>E`. This should send line to the jupyter kernel
5. In jupyter console, press enter to view result

__Check:__
1. Have you set `maplocalleader` ? `echo maplocalleader` -> `,` because I have `let maplocalleader = ','` in my `.vimrc`.
2. Is you jupyter's connection file visible ?

In jupyter-console:
```python
from jupyter_core.paths import jupyter_runtime_dir
jupyter_runtime_dir()  # -> 'C:\\Users\\tin\\AppData\\Roaming\\jupyter\\runtime'
```

In Cmd:
```
cd C:\Users\tin\AppData\Roaming\jupyter\runtime
dir
```
Should give you
```text
C:\Users\tin\AppData\Roaming\jupyter\runtime>dir
 Volume in drive C has no label.
 Volume Serial Number is 940D-791B

 Directory of C:\Users\tin\AppData\Roaming\jupyter\runtime

12/31/2019  11:00 AM    <DIR>          .
12/31/2019  11:00 AM    <DIR>          ..
12/31/2019  11:00 AM               274 kernel-12464.json
               1 File(s)            274 bytes
               2 Dir(s)  25,754,914,816 bytes free
```
Then your kernel connection file id is `12464`, it is the PID of the process creating the kernel (here `jupyter-console`, it's first client).

If you are curious: `type kernel-12474.json` (type is the windows `cat`):
```text
{
  "shell_port": 51878,
  "iopub_port": 51879,
  "stdin_port": 51880,
  "control_port": 51881,
  "hb_port": 51882,
  "ip": "127.0.0.1",
  "key": "a574763a-cfa30f8b5a6c5f184b93386b",
  "transport": "tcp",
  "signature_scheme": "hmac-sha256",
  "kernel_name": ""
}
```

Then you can understand that `jupyter-vim` needs this file to find the kernel sockets (here especially the one called `io_pub` located at `127.0.0.1:51879`. You got it ? It is on __MY__ machine (hence the `127.0.0.1` for the `ip`). You can connect to this kernel with multiple client (jupyter-vim, jupyter-notebook or 10 instances of jupyter-console which would be really useless).

If you want to go further. Don't read the doc, read the code !

<hr width="100%">

# Show

A working section looks like:

<img  align="left" width=20% src="images/windows_jupyter_1.png">

__Type:__ `:JupyterConnect` (in Vim)

<img  align="left" width=20% src="images/windows_jupyter_2.png">

__See:__ `Connected: 2148` output

<img  align="left" width=20% src="images/windows_jupyter_3.png">

__Press:__ `g<` for more output (or `:messages`)

<img  align="left" width=20% src="images/windows_jupyter_3_cmd.png">

__Press:__ `<Enter>` (in jupyter-client). <br>
You will not see the remote output if did not set `c.ZMQTerminalInteractiveShell.include_other_output = True` (adviced in [Readme.md](https://github.com/jupyter-vim/jupyter-vim/blob/master/README.md)) <br>
__Type:__ `_res` -> the hostname

<img  align="left" width=20% src="images/windows_jupyter_4_cmd.png">

__Type:__ `gg,eG` or `gg,Ej,E` (in Vim) assuming `,` is your `maplocalleader`.
__Type:__ `<Enter>` then `vim_var` (in Jupyter) and it shhould be set from jupyter-vim client

```text

Main Controls - *FIGlet and AOL Macro Fonts Supported*
Font:
Character Width:
Character Height:
Type Something 
	
	
Other Stuff From patorjk.com That You Might Like:

    Typing Speed Test
    Keyboard Layout Analzyer
    Text Color Fader
    Snake Game
    My Photography Site
    Main Page

patorjk.com

 ___                                     _           _           _                    
(  _`\                                  ( )_        (_ )        ( )_  _               
| ( (_)   _     ___     __   _ __   _ _ | ,_) _   _  | |    _ _ | ,_)(_)   _     ___  
| |  _  /'_`\ /' _ `\ /'_ `\( '__)/'_` )| |  ( ) ( ) | |  /'_` )| |  | | /'_`\ /' _ `\
| (_( )( (_) )| ( ) |( (_) || |  ( (_| || |_ | (_) | | | ( (_| || |_ | |( (_) )| ( ) |
(____/'`\___/'(_) (_)`\__  |(_)  `\__,_)`\__)`\___/'(___)`\__,_)`\__)(_)`\___/'(_) (_)
                     ( )_) |                                                          
                      \___/'                                                          

```
 



__Click__ on environment variables <br>
