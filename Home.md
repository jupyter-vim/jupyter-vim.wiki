Welcome to the jupyter-vim wiki.

You should first read the [README.md](https://github.com/jupyter-vim/jupyter-vim/blob/master/README.md) and the [:h jupyter-vim.txt](https://github.com/jupyter-vim/jupyter-vim/blob/master/doc/jupyter-vim.txt) (they are also on your machine after a clone).

This is an extended documentation aimed to stay online.

## Content

- [Supported kernel languages](Supported-kernel-languages)
- [Troubleshooting Windows](Troubleshooting-Windows)
- [Troubleshooting Unix](Troubleshooting-Unix)

- [Developper](Developper)
- [Todo](Todo)


## Generic Troubleshoot

### 1 Plugin

* 1.1: `:echo g:loaded_jupyter_vim` -> `1` ? Or ensure the plugin is available `:h pack` 
* 1.2. `:set filetype` -> `python` ? Or the command and maps are not defined as jupyter-vim only define them for known filetypes
* 1.3: `:echo b:jupyter_kernel_type` -> `python` ? Or bug in `plugin/jupyter.vim`
* 1.4: `:JupyterConnect` -> command exists ? Or bug in `autoload/jupyter/load.vim`


### 2 Autoload

2.1: `:call jupyter#load#MakeStandardCommands()` ? Command should be defined anyway

### 3 python

3.1: `:python3 print(_jupyter_session)` -> `<jupyter_vim.JupyterVimSession object at 0x7f15cd4e5650>` ? Or bug in `pythonx/*` => Send the error message in the issue
