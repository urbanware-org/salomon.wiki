# Interactive dialogs

<img src="https://raw.githubusercontent.com/urbanware-org/salomon/master/wiki/salomon_dialog_inputfile.png" alt="Salomon interactive dialog" align="right"/>Since version 1.9.0 you can use interactive dialogs instead of or in combination with command-line arguments by giving either the `--dialogs` or `--interactive` argument:

```
./salomon.sh --dialogs
```

However, if you give further arguments like this 

```
./salomon.sh --dialogs -a monitor -i /var/log/foobar.log -c foo_colors.cfg
```

those values will be automatically applied to the dialogs. For example, the dialog window asking for the input file will already contain `/var/log/foobar.log`, which can still be changed.

The dialogs inside the text-based user interface can be displayed using the tools `dialog` and `whiptail`. By default, *Salomon* automatically detects which of both is installed and uses the the corresponding one. If both are installed, `dialog` is being preferred.

However, you can explicitly set the one you want to use inside `salomon.cfg`. For example, if you want to only use `whiptail`, edit the file and set the value of the option `dialog_program` from `auto` to `whiptail`:

```ini
dialog_program=whiptail
```

Furthermore, you can set which dialogs should be shown when using interactive mode. For example, if you want to disable the welcome dialog, edit `salomon.cfg` and change the value of the option `dialog_show_welcome` from `1` to `0`:

```ini
dialog_show_welcome=0
```

[Top](#)
