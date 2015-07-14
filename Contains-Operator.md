Checks whether parameter 1 contains parameter 2. Comes in two flavors, `Contains` which takes casing into account, and `ContainsIgnoreCase` which doesn't.

| What       | Type |
| ----------- | -------- |
| Syntax | `Contains[IgnoreCase](param1, param2)` |
| Parameter 1 | string |
| Parameter 2 | string |
| Return type | bool |

**Example**: `ContainsIgnoreCase($companyName, "Ltd.")`

## Operator Configuration

By using the following XML code in the configuration file, the `Contains` operator may be generally made behave as the `ContainsIgnoreCase` operator:

```xml
<OperatorConfigs>
  <OperatorConfig name="Contains">ignorecase</OperatorConfig>
</OperatorConfigs>
```
