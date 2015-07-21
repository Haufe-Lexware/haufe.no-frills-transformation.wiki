Use the ˋFileExtˋ operator to retrieve the extension (suffix) of a file name.

| What | Type |
|------|------|
| Syntax | ˋFileExt(fileName)ˋ |
| fileName | string |
| Return type | string |

The operator looks for the last dot ˋ.ˋ in the file name and returns what is to the right of it.

**Example**: ˋFileExt("C:\Temp\this_is_a_file.csv")ˋ will return ˋextˋ.