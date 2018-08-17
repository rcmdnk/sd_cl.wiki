## Main functions: sd/cl

`sd_cl` will load new functions:

* `sd` (Save Directory)
* `cl` (Change to the Last directory)

`sd` saves the current directory to the directory history file.

If you give a directory name, it saves the given directory.

`cl` is used to change the directory to saved directories.

If it is called w/o arguments, you will move to the last saved directory by `sd`.

It is useful if you are working with GNU screen or tmux.
You can easily move to other window's directory.

# Use the selection mode to select from the history

By the default, 20 directories are kept as a history.

You can choose from the history by using `cl -c` and go there.

This command invokes a selection tool defined by `SD_CL_TOOL`,
one of the installed selection tools or shell interactive selection.
(See below for more details.)

## Other lists

The default list is made by `sd` command.

You can make another independent list  (predefined list) by `sd -p`.

You can select from the predefined list by `cl -p`

If you are using GNU screen or tmux,
`cl -w` gives a list of directories in each window/pane.

`cl -r` gives a list of the directory usage ranking.

If you go back, use `cl -b` which shows a history of your `cd`.

`cl -v` starts interactive moving mode like vim.

* `sd` at Window 1 (e.g. directory: `~/usr/etc`).
* `cl` at Window 2, then you are in `~/usr/etc` at Window 2, too.