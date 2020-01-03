Guide for Developpers / Contributors:

## Content
File, priority, description

```text
├── autoload
│   ├── jupyter_monitor_console.vim    # 9 If monitor_console, the __jupyter_term__ buffer description and callbacks
│   └── jupyter.vim                    # 2 Commands and mapping   <---------------------+
├── demo.png                           # 10 Doc: for readme.md                          |
├── doc                                                                                 |
│   ├── jupyter-vim.txt                # 10 Doc:                                        |
├── ftplugin                           # TODO remove ?                                  |
├── monitor.py                         # 10 Helper: to monitor see messages             2
├── plugin                                                               +--------------+-----+
│   └── jupyter.vim                    # 1 Vim autocommands         <- 1 | Start Here         |
├── pythonx                                to launch everything          +--------------+-----+
│   ├── jupyter_vim.py                 # 3 The python implmentation of the commands <---3
│   ├── message_parser.py              # 4 Helper class and methods
│   ├── language.py                    # 5 Language kernel interface 
│   ├── monitor_console.py             # 9 If monitor console, define the buffer filling
└── README.md                          # 10 Doc on github

```