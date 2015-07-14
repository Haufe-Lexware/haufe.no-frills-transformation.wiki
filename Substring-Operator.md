The substring operator. Takes one string and two integer parameters.

| What       | Type |
| ----------- | -------- |
| Syntax | `Substring(string, offset, length)` |
| Parameter 1 | string |
| offset | int |
| length | int |
| Return type | int |

The `Substring` operator follows these rules:
* If the offset is larger than the string length, the operator returns `""`
* If the length is larger than the string length minus the offset, the operator returns the entire string from the offset on (but does not pad!)
* If the length is negative, the entire string from offset on is returned.
