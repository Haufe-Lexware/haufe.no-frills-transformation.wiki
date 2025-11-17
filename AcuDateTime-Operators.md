Converts date strings to Acumatica-compatible datetime format with milliseconds.

## Description

The `acudatetime` operator converts various date string formats into Acumatica's standard datetime format: `yyyy-MM-dd HH:mm:ss.fff`. It handles ISO 8601 formats and strips trailing zeros from milliseconds while preserving up to 3 decimal places.

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| dateString | String | The date string to convert. Can be any format parseable by .NET DateTime or ISO 8601 format like "2022-06-02T09:25:36.0830000" |

## Return Value

Returns a date string in format `yyyy-MM-dd HH:mm:ss.fff` (e.g., "2022-06-02 09:25:36.083").

Returns an empty string if the input is null, empty, or whitespace.

## Example

### Configuration

```xml
<Field name="CreatedDateTime">acudatetime($Created)</Field>
<Field name="ModifiedDateTime">acudatetime($LastModified)</Field>
```

### Input Data

| Created                        | LastModified           |
|--------------------------------|------------------------|
| 2022-06-02T09:25:36.0830000   | 2023-01-15 14:30:00    |
| 2021-12-25T00:00:00.0000000   | 12/31/2022 23:59:59    |
| 2024-03-10T15:45:30.1234567   |                        |

### Output

| CreatedDateTime         | ModifiedDateTime        |
|-------------------------|-------------------------|
| 2022-06-02 09:25:36.083 | 2023-01-15 14:30:00.000 |
| 2021-12-25 00:00:00     | 2022-12-31 23:59:59.000 |
| 2024-03-10 15:45:30.123 |                         |

## Behavior

1. **Parseable dates**: If the input can be parsed by .NET's `DateTime.TryParse()`, it's formatted as `yyyy-MM-dd HH:mm:ss.fff`
2. **ISO 8601 format**: For strings like "2022-06-02T09:25:36.0830000":
   - Replaces "T" with a space
   - Strips trailing zeros from milliseconds
   - Truncates to 3 decimal places if more are present
   - If all milliseconds are zero, omits the decimal part

## Notes

- The operator preserves up to 3 decimal places for milliseconds
- Trailing zeros in milliseconds are removed
- Empty or whitespace input returns an empty string
- The "T" separator in ISO 8601 format is replaced with a space

## See Also

- [acudatetime2 Operator](README-acudatetime2.md) - Similar operator without milliseconds
- [acudatetimenow Operator](README-acudatetimenow.md) - Returns current datetime
