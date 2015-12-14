# Eclipse setup

If you are developing on Windows, it is essential to configure Eclipse to follow the DepAn source code conventions.  By default, file encodings and line endings are mis-configured in Eclipse on Windows.  Although git and Eclipse will try to transform the files "correctly", it's just better to edit the text with Unix conventions:

* UTF-8 Character Encoding (vs. Windows CP-1252)
* Newline only for end of line (vs. Windows carriage-return + newline) 

When you start a new Eclipse workspace, there are two preference items under *General > Workspace* to change before importing any projects.

| Preferences label | Preference value |
| ------------- | ----------- |
| General > Workspace > Text file encoding | Other: UTF-8 |
| General > Workspace > New text file line delimiter | Other: Unix |

Failing to set these properties leads to a number of inconsistency with git and other development tools.  Some care is still necessary to avoid checking in non-conforming text, but *File > Convert Line Delimiters To > Unix* handles most cases.

## Troubleshooting

Despite the preference changes above, some Eclipse functions seem to create files with the platform line separator ("/n/r") instead of the workspace line separator ("/n").  Use the menu item *File > Convert Line Delimiters To > Unix* to convert any file that git reports has converting the line endings.