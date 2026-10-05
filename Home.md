# ***Salomon*** <img src="https://raw.githubusercontent.com/urbanware-org/salomon/master/icons/png/salomon_256x256.png" alt="Salomon logo" height="48px" width="48px" align="right"/>

**Table of contents**
*   [Quick start](#quick-start)
*   [Requirements](#requirements)
*   [Documentation and usage](#documentation-and-usage)
*   [Palette for 256 colors](#palette-for-256-colors)
*   [Formatting options](#formatting-options)
*   [Useless facts](#useless-facts)

----

## Quick start

You can get started with *Salomon* in less than two minutes by reading the [quick start guide](Quick-start).

[Top](#)

## Requirements

The *Salomon* project was developed on (and for) the *Bash* shell, which is the default shell on many *Unix*-like systems (or at least *Linux* distributions). No matter which shell you are using, the *Bash* shell (version 4.3 or higher) must be installed.

You may run the [compatibility check script](https://github.com/urbanware-org/salomon/wiki/Compatibility-check-script) which returns if all requirements are fulfilled. The additional requirements should already be pre-installed or are optional in order to use certain features.

Details about the additional requirements can be found in the included `REQUIREMENTS` file.

[Top](#)

## Documentation and usage

You can find fundamental usage information inside this wiki. See the sidebar for the corresponding page.

In the `docs` sub-directory of the project, there are plain text files containing a detailed documentation for each component with further information and usage examples.

There also is the a dialog-based help script (`help.sh`) which simply displays those files using a shell dialog tool. However, in order to display the documentation files with dialogs, either `dialog` or the `whiptail` tool must be installed.

[Top](#)

## Palette for 256 colors

Since *Salomon* version 1.8.0, you can choose from a 256-color palette instead of just the first typical 16 pre-defined colors to highlight the output.

Further information can be found on the [color configuration files](Color-configuration-files) page as well as inside the file `sample_colors.cfg` located in the `colors` sub-directory.

<img src="https://raw.githubusercontent.com/urbanware-org/salomon/master/wiki/salomon_color_table_scaled.png" alt="256-color palette"/>

[Top](#)

## Formatting options

Since *Salomon* version 1.23.0, you can also highlight lines with the additional formatting options like bold and underlined text.

Further information can be found on the [color configuration files](Color-configuration-files) page as well as inside the file `sample_colors.cfg` located in the `colors` sub-directory.

<img src="https://raw.githubusercontent.com/urbanware-org/salomon/master/wiki/format_list.gif" alt="Format list"/>

[Top](#)

## Useless facts

### Miscellaneous

*   The project name is an abbreviation for ***Sa****ne* ***lo****g* *file* ***mon****itor*.
*   The original notation of the project name was *SaLoMon*.
*   The first version uploaded on *GitHub* was *Salomon* 1.6.2 built on April 30<sup>th</sup>, 2015.

### *Pylomon* project
<img src="https://raw.githubusercontent.com/urbanware-org/salomon/master/wiki/pylomon.png" alt="Pylomon logo" height="96px" width="96px" align="left"/>When I started developing *Salomon*, it used to be a small and simple log monitoring tool. Gradually, features have been added and so the complexity of the code arose.

During this realization I thought about rewriting the project with *Python* named *Pylomon* (***Py****thon-based* ***lo****g* *file* ***mon****itor*) in order to use less code and make it more readable.

However, I dropped this plan (at least for now), because the *Salomon* project works quite well and it is still easily enhanceable despite complex code constructs.

[Top](#)
