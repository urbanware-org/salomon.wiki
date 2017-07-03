The installation script allows to install or uninstall the project automatically.

Notice that both processes require superuser privileges.

## Install

The project will be installed to `/opt/salomon` and a symbolic link to its main script will be created in `/usr/local/bin` by default. If the directory `/usr/local/bin` does not exist, the symbolic link will be created inside `/usr/bin` instead.

Now, to install, type one of the following commands, depending on the way you prefer.

Either as normal user via `sudo` 
```
$ sudo ./install.sh
```
or directly when logged in as `root`):

```
# ./install.sh
```

After installing *SaLoMon*, it can simply be run by typing its name in lowercase followed by the arguments to use. For example:

```
$ salomon --help
```

## Uninstall

To uninstall, type one of the following commands, depending on the way you prefer.

Either as normal user via `sudo` 
```
$ sudo ./install.sh -u
```
or directly when logged in as `root`):

```
# ./install.sh -u
```

```
$ sudo ./install.sh -u
```
```
# ./install.sh -u
```

## Further information

Details can be found inside the `usage_install.txt` file in the `docs` sub-directory of the project.