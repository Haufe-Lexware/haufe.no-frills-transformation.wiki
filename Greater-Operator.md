The `Greater` and `GreaterEqual` operators compare two parameters and returns boolean `true` if the first parameter is greater than (or equal to) the second parameter.

These two parameters behave differently depending on the parameters return types:

* If both parameters return an `int` value, the operation compares the values numerically
* Otherwise, the operation compares the values as `string` values.

| What       | Type |
| ----------- | -------- |
| Syntax | `Greater[Equal](param1, param2)` |
| Parameter 1 | int, string |
| Parameter 2 | int, string |
| Return type | bool |

**Examples**:

* `Greater("Peter", "Paul")` returns `true`
* `Greater("Amanda", "Amanda")` returns `false`
* `GreaterEqual("Amanda", "Amanda")` returns `true`
* `GreaterEqual(50, 70)` returns `false`
* `Greater("99929928989238923", "Aaron")` returns `false` (as the values are treated as `string`s)

