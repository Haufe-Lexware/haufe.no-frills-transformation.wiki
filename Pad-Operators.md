The `PadLeft` and `PadRight` operators pad a string to either the left or the right with a given character and a given length.

| What       | Type |
| ----------- | -------- |
| Syntax | `Pad<Left Right>(param1, param2, param3)` |
| Parameter 1 | any |
| Parameter 2 | int |
| Parameter 3 | string (length 1) |
| Return type | bool |

Parameter 1 is examined and padded to the length specified in `param2`, using the character specified in `param3`.

**Examples**:

* `PadLeft($Key, 10, "0")` would turn `1255673` into `0001255673`
* `PadRight($Name, 20, "_")` would turn `Company Name` into `Company Name________`


