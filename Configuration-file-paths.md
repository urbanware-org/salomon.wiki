# Configuration file paths

----

You do not have to give the full path to the config files for *Salomon* if these are located in the corresponding sub-directories.

So, in case you only give the file name (instead of the path) for the color or filter config like this

```
./salomon.sh -a monitor -i /tmp/foobar.log -c colors.cfg -f filter.cfg
```

the current working directory will be checked for these config files first. If these do not exist there, *Salomon* will check for them inside the config sub-directories (`colors` and `filters`) of its script directory.