# Handling file paths containing certain characters

**Table of contents**
*   [General information](#general-information)
*   [Escaping certain characters](#escaping-certain-characters)
    *   [Whitespaces](#whitespaces)
    *   [Quotation marks](#quotation-marks)
    *   [Backslashes](#backslashes)

----

## General information

Paths which contain spaces must either be enclosed with (single or double) quotes or given with escaped whitespaces.

Escaping also applies to special characters such as quotes or backslashes inside the file name. Due to the fact, that backslashes are escape characters, it is most unlikely that a file path contains one.

Below you can find a few examples of escaped characters.

[Top](#)

## Escaping certain characters

### Whitespaces



| File path                                | Escaped                                      |
| :--------------------------------------- | :------------------------------------------- |
| `/home/johndoe/server mails.log`       (single space)  | `/home/johndoe/server\ mails.log`            |
| `/home/johndoe/server user logins.log` (multiple spaces)  | `/home/johndoe/server\ user\ logins.log`     |
| `/home/johndoe/server   user logins.log` (multiple consecutively)| `/home/johndoe/server\ \ \ user\ logins.log` |

| Type                            | File path                                | Escaped                                      |
| :------------------------------ | :--------------------------------------- | :------------------------------------------- |
| Single space                    | `/home/johndoe/server mails.log`         | `/home/johndoe/server\ mails.log`            |
| Multiple spaces          | `/home/johndoe/server user logins.log`   | `/home/johndoe/server\ user\ logins.log`     |
| Multiple (consecutively) | `/home/johndoe/server   user logins.log` | `/home/johndoe/server\ \ \ user\ logins.log` |



### Quotation marks

**Single quotes**

*   File path:  `/home/johndoe/output of 'tail'.log`
*   Escaped:    `/home/johndoe/output\ of\ \'tail\'.log`

**Double quotes**

*   File path:  `/home/johndoe/output of "tail".log`
*   Escaped:    `/home/johndoe/output\ of\ \"tail\".log`

### Backslashes

Most unlikely, but just in case:

*   File path:  `/home/johndoe/foo\bar.log`
*   Escaped:    `/home/johndoe/foo\\bar.log`

[Top](#)
