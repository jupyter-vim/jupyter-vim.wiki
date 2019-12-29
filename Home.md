Welcome to the jupyter-vim wiki.

You should first read the [README.md](https://github.com/jupyter-vim/jupyter-vim/blob/master/README.md) and the [:h jupyter-vim.txt](https://github.com/jupyter-vim/jupyter-vim/blob/master/doc/jupyter-vim.txt) that are on your machine too after a clone.
This is an extended documentation aimed to stay online.

## Content

- [Supported kernel languages](#Supported-kernel-languages)


## Supported kernel languages

The list of existing jupyter kernel can be found in a [github jupyter doc](https://github.com/jupyter/jupyter/wiki/Jupyter-kernels).

- [C++](#C++)
- [Java](#Java)
- [JavaScript](#Javascript)
- Julia
- [Perl](#Perl)
- Python (you be installed with jupyter: jupyter is written in python)
- [Ruby](Ruby)

To run one of these kernels:
1. `jupyter-kernelspec list` -> See kernel installed: get the `java` argument of the following command
2. `jupyter-console  --kernel java` -> Launch jupyter-console with java kernel (console can be replaced by qtconsole or notebook)

### C++

* [C++ at Github](https://github.com/QuantStack/xeus-cling)
Installation requires a conda python
```sh
conda create -n cling
conda activate cling  # Or `source activate cling` for conda < 4.6
conda install xeus-cling -c conda-forge
```
* Works perfectly
* But, as 2019, you cannot redefine variables: get a `redefinition error`. Which is understandable from a gcc point of view. Cling as corrected the issue, will soon be in production and these lines must be deleted. More [on xeus-cling issue](https://github.com/jupyter-xeus/xeus-cling/issues/91). The current workaround is to use lambda function
```cpp
// Cell 1
#include <iostream>
void (*myFunc)() = nullptr;
// Cell 2
myFunc = []()->void {
    std::cout << "See ?";           
};
myFunc();
// Cell 3
myFunc = []()->void {
    std::cout << "I can change";           
};
myFunc();
```

### Java

* [Java at Github](https://github.com/SpencerPark/IJava)
installation requires a decently recent jdk (>=9)
```sh
git clone https://github.com/SpencerPark/IJava.git
cd IJava/
./gradlew installKernel
```
* Works super well (even too fast)

### JavaScript

* [JavaScript at Github](https://github.com/n-riesco/ijavascript)

```sh
sudo apt-get install nodejs npm jupyter-notebook
npm config set prefix $HOME
npm install -g ijavascript
ijsinstall
```
* Works perfectly

### Perl

* [Perl at Github](https://github.com/EntropyOrg/p5-Devel-IPerl)
```sh
sudo apt install libzmq3-dev 
cpanm Devel::IPerl
```

* As of 2019, some Json parsing bugs can occur and crash the kernel → try to send well-formed Perl code.

### Ruby

* [Ruby at Github](https://github.com/SciRuby/iruby)
```sh
sudo apt install libtool libffi-dev ruby ruby-dev make
sudo apt install libzmq3-dev libczmq-dev

gem install ffi-rzmq
gem install iruby --pre
iruby register --force
```
* As of 2019, the kernel crash on any ruby error, apparently the `execute` part of the `REPL` do not catch errors. 
