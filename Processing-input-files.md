# Processing input files

----

## Relevant keystrokes

The *Salomon* process (no matter if monitoring or analyzing) can be canceled at any time by pressing the universal and well-known **Ctrl**+**C** keystroke.

Furthermore, the *Bash* shell also provides built-in keystrokes to pause ("freeze") the output and, of course, to resume again.

By pressing **Ctrl**+**S** the output freezes until defreezing it again using **Ctrl**+**Q** or the **Return** key.

[Top](#)

## Monitoring files

This feature uses the follow mode of the `tail` utility to return the lines of the file and colorizes the output with user-defined colors. The file will be monitored until the user cancels the process.

For example, if you want to monitor the file `/var/log/foobar.log` using the file `foo_colors.cfg` to colorize certain lines, type:

```
./salomon.sh -a monitor -i /var/log/foobar.log -c foo_colors.cfg
```

Alternatively, you can also give the `--monitor` command-line argument instead of `-a monitor`.

[Top](#)

## Analyzing files

Instead of monitoring a file, it is also possible to analyze it. This will simply return its lines and colorize certain of them, then exit.

For example, if you want to analyze the file `/var/log/foobar.log` using the file `foo_colors.cfg` to colorize certain lines, type:

```
./salomon.sh -a analyze -i /var/log/foobar.log -c foo_colors.cfg
```

Alternatively, you can also give the `--analyze` command-line argument instead of `-a analyze`.

[Top](#)

## Multiple input files

You can also provide multiple (two or more) input files at once. When analyzing files, they will be processed one by another.

For example, if you want to monitor the files `/var/log/foo.log` and `/var/log/bar.log` using the file `foo_colors.cfg` to colorize certain lines, type:

```
./salomon.sh -a monitor -i /var/log/foo.log -i /var/log/bar.log -c foo_colors.cfg
```

[Top](#)

## Merging input files

<img src="https://raw.githubusercontent.com/urbanware-org/salomon/master/wiki/merge.png" alt="Merge sign" align="right"/>If multiple input files are analyzed, they are processed one after the other by default.

However, in some cases it is useful to be able to merge several log files of the same type (e.g. mail logs) into one, especially when working with timestamps.

```
./salomon.sh -a monitor -i /var/log/maillog_1.log -i /var/log/maillog_2.log -i /var/log/maillog_3.log -c foo_colors.cfg --merge
```

When using `--merge` with monitoring mode, it simply hides the file separators inside the output.

[Top](#)
