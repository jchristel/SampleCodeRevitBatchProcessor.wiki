# Common library methods
These methods are used repeatedly in the code samples provided. In order for the library to be accessible to the script using it, it will either need to be located in the same folder as the script and referenced:

```python
import Common as com
```

or if located elsewhere referenced as follows:

```python
import sys
sys.path += [commonLibraryLocation_, otherlocation_]
import Common as com
```
