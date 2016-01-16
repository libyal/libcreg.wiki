# Python development

## Get version
```
import pycreg

pycreg.get_version()
```

## Open file
```
import pycreg


creg_file = pycreg.file()

creg_file.open("NTUSER.DAT")

creg_file.close()
```

The explicit call to creg_file.close() is not required.

## Open file using a file-like object
```
import pycreg


file_object = open("NTUSER.DAT", "rb")

creg_file = pycreg.file()

creg_file.open_file_object(file_object)

creg_file.close()
```

The explicit call to creg_file.close() is not required.

## Also see
```
import pycreg

help(pycreg)
help(pycreg.file)
```

