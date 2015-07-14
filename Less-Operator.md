The `Less` and `LessEqual` operators compare two parameters and returns boolean `true` if the first parameter is less than (or equal to) the second parameter.

These two parameters behave differently depending on the parameters return types:

* If both parameters return an `int` value, the operation compares the values numerically
* Otherwise, the operation compares the values as `string` values.

| What       | Type |
| ----------- | -------- |
| Syntax | `Less[Equal](param1, param2)` |
| Parameter 1 | int, string |
| Parameter 2 | int, string |
| Return type | bool |

**Examples**:

* `Less("Peter", "Paul")` returns `false`
* `Less("Amanda", "Amanda")` returns `false`
* `LessEqual("Amanda", "Amanda")` returns `true`
* `LessEqual(50, 70)` returns `true`
* `Less("99929928989238923", "Aaron")` returns `true` (as the values are treated as `string`s)

