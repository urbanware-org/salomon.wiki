# Debugging and testing

Functions from the *SaLoMon* core modules can be changed, enhanced or replaced without editing them. This is quite useful for debugging and testing purposes.

## Using the debug feature

In order to do this, simply create a sub-directory called `debug` inside the main *SaLoMon* directory (where `salomon.sh` is located):

```bash
mkdir debug
```

Next, copy an existing core script from `core` to `debug`, for example:

```bash
cp core/output.sh debug/
```

Now, you can change the script file inside the `debug` sub-directory as you desire. When starting the main *SaLoMon* script again, it will first load all script files from the `core` and then the scripts from the `debug` sub-directory, which will overwrite the functions from `core/output.sh` with those from `debug/output.sh`.

## Disabling the debug feature

To make *SaLoMon* ignore the files inside the `debug` sub-directory, you can either remove its content or simply rename it, which is the recommended way. For example:

```bash
mv debug _debug
```
