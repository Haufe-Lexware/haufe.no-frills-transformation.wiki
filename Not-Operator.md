Negates a boolean value. If passed a `true` value, will return `false`, and vice versa.

| What       | Type |
| ----------- | -------- |
| Syntax | `Not(param1)` |
| Parameter 1 | bool |
| Return type | bool |

**Example**: `Not(IsEmpty($field))`, especially useful for filtering:

```xml
<SourceFilters>
  <SourceFilter>Not(IsEmpty($field))</SourceFilter>
</SourceFilters>
```
