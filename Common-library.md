# Common library methods
These methods are used repeatedly in the code samples provided. In order for the library to be accessible to the script using it, it will either need to be located in the same folder as the script and referenced:

`import Common`

`from Common import *`

or if located elsewhere referenced as follows:

`import sys`

`sys.path.append(commonlibraryLocation)`

`import Common`

`from Common import *`

## Output
Writes data to either the console or the Revit Batchprocessor Log window.

## InTransaction
Wraps a passed in action into a Revit transaction.

## SyncFile
Save the file locally and then synchronises the Revit file with it's central file.
