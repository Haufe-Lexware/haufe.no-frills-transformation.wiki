Concatenates two strings.

| What       | Type |
| ----------- | -------- |
| Syntax | `Concat(param1, param2)` |
| Parameter 1 | string |
| Parameter 2 | string |
| Return type | string |

**Example**: `Concat($firstName, Concat(" ", $lastName))`

## Infix notation

The `Concat` operator may also be noted as an infix operation, using the `+` operator:

| Prefix notation | Infix notation |
|-----------------|----------------|
| `Concat($this, $that)` | `$this + $that` |
| `Concat($FirstName, Concat(" ", $LastName))` | `$FirstName + " " + $LastName` |
