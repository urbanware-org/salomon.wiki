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

Single space

*   File path:  `/tmp/server mails.log`
*   Escaped:    `/tmp/server\ mails.log`

Multiple spaces

*   File path:  `/tmp/server user logins.log`
*   Escaped:    `/tmp/server\ user\ logins.log`

Multiple spaces (consecutively)

*   File path:  `/tmp/server   user logins.log`
*   Escaped:    `/tmp/server\ \ \ user\ logins.log`

### Quotation marks

Single quotes

*   File path:  `/tmp/output of 'tail'.log`
*   Escaped:    `/tmp/output\ of\ \'tail\'.log`

Double quotes:

*   File path:  `/tmp/output of "tail".log`
*   Escaped:    `/tmp/output\ of\ \"tail\".log`

### Backslashes

Most unlikely, but just in case:

*   File path:  `/tmp/foo\bar.log`
*   Escaped:    `/tmp/foo\\bar.log`

[Top](#)
