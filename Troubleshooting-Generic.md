Step by step troubleshoot. These steps should locate the bug.


### 1 Plugin

* 1.1: `:echo g:loaded_jupyter_vim` -> `1` ? Or ensure the plugin is available `:h pack` 
* 1.2. `:set filetype` -> `python` ? Or the command and maps are not defined as jupyter-vim only define them for known filetypes
* 1.3: `:echo b:jupyter_kernel_type` -> `python` ? Or bug in `plugin/jupyter.vim`
* 1.4: `:JupyterConnect` -> command exists ? Or bug in `autoload/jupyter/load.vim`


### 2 Autoload

* 2.1: `:call jupyter#load#MakeStandardCommands()` ? Command should be defined anyway

### 3 python

* 3.1: `:python3 print(_jupyter_session)` -> `<jupyter_vim.JupyterVimSession object at 0x7f15cd4e5650>` ? Or bug in `pythonx/*` => Send the error message in the issue

### ∞ More

Remember that `the trust is in the code`

* ∞.1. See [Windows](Troubleshooting-Windows) or [Unix](Troubleshooting-Unix) for OS specific and [dev](Developper) for file system understanding
* ∞.2. Raise an issue, we'll be proud to help you or shamed to be as troubled as you
* ∞.3. Make a pull request to help future users