The installation script allows to install or uninstall the project automatically.

Notice that this process requires superuser privileges.

The project will be installed to `/opt/salomon` and a symbolic link to its main script will be created in `/usr/local/bin` by default. If the directory `/usr/local/bin` does not exist, the symbolic link will be created inside `/usr/bin` instead.

Now, to install, type one of the following commands

```bash
$ sudo ./install.sh
```
```bash
# ./install.sh
```

Further details can be found inside the `usage_install.txt` file in the `docs` sub-directory of the project.