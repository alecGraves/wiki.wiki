## tmux
### What is tmux?
tmux is the Terminal MUltipleXer!

It is incredibly useful when you want to use a computer over ssh and do not want to keep opening and authenticating new sessions in new terminal windows.

Basically it is a terminal window-manager that allows you to open multiple terminal windows from one terminal. Plus it can stay open when you log-out of the machine.

Pretty cool, right? I know! That is why I am making this super-useful guide of hotkeys and commands.

### Commands
`tmux` open a new tmux sessions

`tmux list-sessions` list active tmux sessions by number

`tmux attach-session -t <number>` attach to a specific session number (ex. `tmux attach-session -t 0` attaches to session `0`).


`[ctrl + b] + [d]` (from tmux window) detach from current session

`[ctrl + b] + ["]` (from tmux window) split window horizontally |

`[ctrl + b] + [%]` (from tmux window) split window vertically -
