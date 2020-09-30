# ***Salomon*** <img src="https://raw.githubusercontent.com/urbanware-org/salomon/master/icons/salomon_256x256.png" alt="Salomon logo" height="48px" width="48px" align="right"/>

**Table of contents**
*   [Quick start](#quick-start)
*   [Documentation and usage information](#documentation-and-usage-information)
*   [Palette for 256 colors](#palette-for-256-colors)
*   [Useless facts](#useless-facts)

----

## Quick start

You can get started with *Salomon* in less than two minutes by reading the [quick start guide](Quick-start).

[Top](#)

## Documentation and usage information

### Components

Detailed information about the usage of the components can be found below.

#### Main component `salomon.sh`

> The documentation below about the main component is incomplete, yet.<br>You may take a look at `usage_salomon.txt` inside the `docs` sub-directory instead.

*   Managing [color configuration files](Color-configuration-files)
*   [Colorizing and highlighting certain lines](https://github.com/urbanware-org/salomon/wiki/Colorizing-and-highlighting-certain-lines)
*   [Processing input files](https://github.com/urbanware-org/salomon/wiki/Processing-input-files) (analyze and monitor files)
*   [Handling file paths containing certain characters](https://github.com/urbanware-org/salomon/wiki/Handling-file-paths-containing-certain-characters)
*   Using [interactive dialogs](https://github.com/urbanware-org/salomon/wiki/Interactive-dialogs)

#### Additional components

*   [Installation script](Installation-script) `install.sh`
*   [Compatibility script](Compatibility-script) `compat.sh`

#### Documentation files

In the `docs` sub-directory of the project, there are plain text files also containing a detailed documentation for each component with further information and usage examples.

### Color configuration files



[Top](#)

## Palette for 256 colors

Since *Salomon* version 1.8.0, you can choose from a 256-color palette instead of just the first typical 16 pre-defined colors to highlight the output.

Further information can be found on the [color configuration files](Color-configuration-files) page as well as inside the file `sample_colors.cfg` located in the `colors` sub-directory.

<img src="https://raw.githubusercontent.com/urbanware-org/salomon/master/wiki/salomon_256colors.png" alt="256-color palette"/>

[Top](#)

## Useless facts

### Miscellaneous

*   The project name is an abbreviation for ***Sa****ne* ***lo****g* *file* ***mon****itor*.
*   The original notation of the project name was *SaLoMon*.
*   The first version uploaded on *GitHub* was *Salomon* 1.6.2 built on April 30<sup>th</sup>, 2015.

### *Pylomon* project

<img src="https://raw.githubusercontent.com/urbanware-org/salomon/master/wiki/pylomon.png" alt="Pylomon logo" height="48px" width="48px" align="left"/>When I started developing *Salomon*, it used to be a small and simple log monitoring tool. Gradually, features have been added and so the complexity of the code arose.

During this realization I thought about rewriting the project with *Python* named *Pylomon* (***Py****thon-based* ***lo****g* *file* ***mon****itor*) in order to use less code and make it more readable.

However, I dropped this plan (for now), because the *Salomon* project works quite well and it is still easily enhanceable despite complex code constructs.

[Top](#)
