# Migrating to *Salomon*

**Table of contents**
*   [Notice](#notice)
*   [Instructions](#instructions)

----

## Notice

These migration instructions are only relevant if you have installed *Salomon* via its `install.sh` script.

Below you can find the installation script steps.

[Top](#)

## Instructions

### Using the installation script

The migration can be done using the `install.sh` script. See the documentation file `usage_install.txt` for details.

### Manual steps

Perform the following steps to migrate:

1.  Download the latest *Salomon* release and extract it.
1.  Backup your `/opt/salomon-bsd` directory.
1.  Navigate to `/opt`, run the installation script as follows:
    ```
    /opt/salomon-bsd/install.sh -u
    ```
1.  Select the option to completely remove *Salomon-BSD*.
1.  Run the installation script from the extracted directors via 
    ```
    /opt/salomon/install.sh -i
    ```
    and select your desired options.
1.  Copy your backed up `salomon.cfg` into `/opt/salomon`.
1.  Copy the contents of the backed up `colors` directory to `/opt/salomon/colors`.
1.  Copy the contents of the backed up `filters` directory to `/opt/salomon/filters`.

The migration should be completed now.

[Top](#)
