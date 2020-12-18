## tmux
### What is tmux?
tmux is the Terminal MUltipleXer!

It is incredibly useful when you want to use a computer over ssh and do not want to keep opening and authenticating new sessions in new terminal windows.

Basically it is a terminal window-manager that allows you to open multiple terminal windows from one terminal. Plus it can stay open when you log-out of the machine.

Pretty cool, right? I know! That is why I am making this super-useful guide of hotkeys and commands.

### Commands
`tmux` open a new tmux session

`tmux list-sessions` list active tmux sessions by number

`tmux attach-session -t <number>` attach to a specific session number (ex. `tmux attach-session -t 0` attaches to session `0`).

`[ctrl + b] + d` detach from current session

`[ctrl + b] + "` split window horizontally |

`[ctrl + b] + %` split window vertically -

`[ctrl + b] + <release> + <arrow key>` switch to a different split

`<hold down> [ctrl + b] + <arrow key>` resize the current split

`[ctrl + b] + [` start scrolling (`q` to quit)

`[ctrl + b] + c` new window

`[ctrl + b] + <0-9>` swap to window # 0 - 9 (ex. `[ctrl + b] + 0` to swap to first window)