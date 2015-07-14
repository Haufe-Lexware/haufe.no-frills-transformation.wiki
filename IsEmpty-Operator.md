The `IsEmpty` operator returns boolean true if the input parameter is empty.

| What       | Type |
| ----------- | -------- |
| Syntax | `IsEmpty(param1)` |
| Parameter 1 | any |
| Return type | string |

In principle, this is short for `Equals(param1, "")`, but looks more readable.

**Example**: `If(IsEmpty($email), "No EMail available", "mailto:" + $email)`