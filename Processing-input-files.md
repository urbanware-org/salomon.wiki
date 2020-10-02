# Processing input files

**Table of contents**
*   [Relevant keystrokes](#relevant-keystrokes)
*   [Monitoring files](#monitoring-files)
*   [Analyzing files](#analyzing-files)
*   [Multiple input files](#multiple-input-files)
*   [Merging multiple input files](#merging-multiple-input-files)


----

## Relevant keystrokes

The *Salomon* process (no matter if monitoring or analyzing) can be canceled at any time by pressing the universal and well-known **Ctrl**+**C** keystroke.

Furthermore, the *Bash* shell also provides built-in keystrokes to pause ("freeze") the output and, of course, to resume again.

By pressing **Ctrl**+**S** the output freezes until defreezing it again using **Ctrl**+**Q** or the **Return** key.

[Top](#)

## Monitoring files

This feature uses the follow mode of the `tail` utility to return the lines of the file and colorizes the output with user-defined colors. The file will be monitored until the user cancels the process.

For example, to monitor the file `/var/log/foobar.log` using the file `foo_colors.cfg` to colorize certain lines:

```
./salomon.sh -a monitor -i /var/log/foobar.log -c foo_colors.cfg
```

Alternatively, you can also give the `--monitor` command-line argument instead of `-a monitor`.

[Top](#)

## Analyzing files

Instead of monitoring a file, it is also possible to analyze it. This will simply return its lines and colorize certain of them, then exit.

For example, to analyze the file `/var/log/foobar.log` using the file `foo_colors.cfg` to colorize certain lines:

```
./salomon.sh -a analyze -i /var/log/foobar.log -c foo_colors.cfg
```

Alternatively, you can also give the `--analyze` command-line argument instead of `-a analyze`.

[Top](#)

## Multiple input files

You can also provide multiple (two or more) input files at once.

When monitoring multiple files a separator will be displayed that shows to which file a new line was last added and when analyzing they will simply be processed one by another.

For example, to monitor the files `/var/log/foo.log` and `/var/log/bar.log` using the file `foo_colors.cfg` to colorize certain lines:

```
./salomon.sh -a monitor -i /var/log/foo.log -i /var/log/bar.log -c foo_colors.cfg
```

Notice that the argument `-i` is required for each input file given.

[Top](#)

## Merging multiple input files

<img src="https://raw.githubusercontent.com/urbanware-org/salomon/master/wiki/merge.png" alt="Merge sign" height="86" width="86px" align="right"/>This feature is primarily intended for the analyzing multiple files.

Usually the files are processed one after another by default. However, in some cases it is useful to be able to merge several log files of the same type (e.g. mail logs) into one, especially when working with timestamps.

This can simply be done using the `--merge` argument. For example:

```
./salomon.sh -a monitor -i /var/log/maillog_1.log -i /var/log/maillog_2.log -i /var/log/maillog_3.log -c foo_colors.cfg --merge
```

When using `--merge` with monitoring mode, it simply removes the file separators from the output.

[Top](#)
