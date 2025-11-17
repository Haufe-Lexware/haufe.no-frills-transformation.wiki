Generates random numbers (not cryptographically safe!).

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| maxNumber | Number | The number range for which a random number will be created, from 0 to maxNumber-1 |

## Return Value

Returns a random integer between 0 and the maximum number provided minus 1.

## Example

### Configuration

```xml
<Field name="Random">random(100)</Field>
```
