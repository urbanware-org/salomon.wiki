# Handling paths containing certain characters

**Table of contents**
*   [General information](#general-information)
*   [Examples](#examples)
    * [Whitespaces](#whitespaces)
    * [Quotation marks](#quotation-marks)
    * [Backslashes](#backslashes)

----

## General information

Paths which contain spaces must either be enclosed with (single or double) quotes or given with escaped whitespaces.

Escaping also applies to special characters such as quotes or backslashes inside the file name. Due to the fact, that backslashes are escape characters, it is most unlikely that a file path contains one.

Below you can find a few examples of escaped characters.

[Top](#)

## Examples

### Whitespaces

#### Single space

*   File path:  `/home/johndoe/server mails.log`
*   Escaped:    `/home/johndoe/server\ mails.log`

#### Multiple spaces

*   File path:  `/home/johndoe/server user logins.log`
*   Escaped:    `/home/johndoe/server\ user\ logins.log`

#### Multiple spaces (consecutively)

*   File path:  `/home/johndoe/server   user logins.log`
*   Escaped:    `/home/johndoe/server\ \ \ user\ logins.log`

### Quotation marks

#### Single quotes

*   File path:  `/home/johndoe/output of 'tail'.log`
*   Escaped:    `/home/johndoe/output\ of\ \'tail\'.log`

#### Double quotes:

*   File path:  `/home/johndoe/output of "tail".log`
*   Escaped:    `/home/johndoe/output\ of\ \"tail\".log`

### Backslashes

Most unlikely, but just in case:

*   File path:  `/home/johndoe/foo\bar.log`
*   Escaped:    `/home/johndoe/foo\\bar.log`

[Top](#)
