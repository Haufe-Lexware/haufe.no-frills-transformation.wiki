
## XML specification

### Logging tag

*Optional tag*

The syntax for the logging tag is as follows:
```xml
<Logger type="type" level="level">configuration</Logger>
```

| Tag/Attribute | Description|
| ------------- | ----------- |
| `Logging` content | Configuration of the logging component; depends on the logger type (see below) |
| `type` | The logger type; out of the box, `std`, `file` and `nil` are supported (see below) |
| `level` | Log logging level; `info`, `warning` and `error` are supported values. |

[Custom loggers can be implementing using the extension mechanism](#loggers).

##### Logger type `std`

The logger type `std` simply outputs logging information to the console (stdout). It does not require any
configuration; the config string is ignored, if it is present.
```xml
<Logger type="std" level="warning" />
```
This configuration outputs all errors and warnings to the console.

If no logger is given explicitly, the default is the `std` logger at `info` level (quite verbose loggin).

##### Logger type `file`

The logger type `file` outputs the log information to a file. The file name must be specified as the
configuration string of the logger component.
```xml
<Logger type="file" level="error">C:\Temp\log.txt</Logger>
```
This configuration outputs only errors to a log file at `C:\Temp\log.txt`.

##### Logger type `nil`

The `nil` logger type suppresses all kinds of log messages. You still get the exit code of the process
though.
```xml
<Logger type="nil" />
```
The log level is not important in this case, as all logs are suppressed anyway. Same applies to the
configuration: There is no configuration available.

### Source and Target tags

**Mandatory tags**

The syntax for source and target tags is as follows:
```xml
<Source config="config string">source URI</Source>
<Target config="config string">target URI</Source>
```

| Tag/Attribute | Description|
| ------------- | ----------- |
| `Source`		| Tag used for the data source of the transformation; must only be present once in the configuration |
| `Target`		| Tag used for the target of the transformation; must only be present once in the configuration |
| `config`		| Configuration string for the reader/writer. The format of this string is depending on the plugin selected for reading/writing to the URI |

##### CSV Reader Configuration Syntax

The CSV Reader which is supplied with NFT out of the box supports the following configuration settings, supplied in this format:

```
option1=value1 option2=value2
```

| Option | Possible values |
| ------ | --------------- |
| `delim`  | Delimiter character; defaults to `','`. Other normal option is `';'` |
| `multiline` | Switches support for multiline CSV records on or off; possible values are `false` or `true`. Defaults to `true` |


##### CSV Writer Configuration Syntax

The CSV Writer which is supplied with NFT out of the box supports the following configuration settings, supplied in this format:

```
option1=value1 option2=value2
```

| Option | Possible values |
| ------ | --------------- |
| `delim`  | Delimiter character; defaults to `','`. Other normal option is `';'` |
| `encoding` | Defines the output encoding of the CSV; defaults to `UTF-8` |

##### Salesforce SOQL reader configuration

More information to come; but I think I need to split up the documentation, this is getting to large and difficult to read.

### <a name="lookupTag"></a>Lookup map definitions

_Optional tags_

The syntax for defining lookup maps is as follows:
```xml
<LookupMaps>
	<LookupMap keyField="key field" name="operator name">
		<Source config="config string">source URI</Source>
	</LookupMap>
</LookupMaps>
```

The tag `LookupMap` may be defined multiply. The tag `LookupMaps` (the container) must only exist once (or not at all, if not needed).

| Tag/Attribute | Description|
| ------------- | ----------- |
| `LookupMaps`	| Container tag for the lookup maps |
| `LookupMap`	| Tag for defining a lookup map |
| `keyField`	| This attribute defines which field in the source is used for indexing. This is the field which will serve as the key for the lookup map. |
| `name`		| The name of the lookup map. This name can be used in expressions to look up values when transforming to output fields. [See section on lookups](#lookup) below (Expression syntax) |
| `Source`		| Tag used for the data source of the lookup map |
| `config`		| Configuration string for the reader. The format of this string is depending on the plugin selected for reading from the URI |

### Filtering

_Optional tags_

The filtering definition section of the configuration file consists of the following parts:
```xml
<FilterMode>filter mode</FilterMode>
<SourceFilters>
	<SourceFilter>boolean filter expression</SourceFilter>
</SourceFilters>
```

| Tag/Attribute | Description|
| ------------- | ----------- |
| `FilterMode`	| This tag decides on the filtering mode; possible values are `AND` and `OR`. In `AND` mode, all filter criteria must be met. In `OR` mode, one or more criteria must be met. |
| `SourceFilters` | Container tag for source filters. |
| `SourceFilter` | Definition of a filter; any number of this tag may exist. Content of this tag must be an Expression which evaluates to a boolean value. The expression may contain all operators available within NFT, [even including lookups](#lookup) |

**Example:**

```xml
<FilterMode>OR</FilterMode>
<SourceFilters>
	<SourceFilter>StartsWith($LastName, "A")</SourceFilter>
	<SourceFilter>StartsWith($LastName, "B")</SourceFilter>
</SourceFilters>
```
This filter definition will take all source rows in which the field `LastName` starts with either A or B.

### <a name="fields"></a>Field definitions

**Mandatory tags**

Within the `Mappings` tags, the output fields are defined using expressions.
```xml
<Mappings>
  <Mapping>
    <Fields>
	  <!-- Multiple occurance -->
      <Field name="field name" maxSize="max size">field expression</Field>
    </Fields>
  </Mapping>
</Mappings>
```

| Tag/Attribute | Description|
| ------------- | ----------- |
| `Mappings`    | Container tag for mappings |
| `Mapping`     | Container tag for a single mapping. Currently, NFT only supports a single mapping, this might change in the future, though |
| `Fields`      | Container tag for field definitions. |
| `Field`       | Field definition. Must contain a field expression evaluating to a string (or bool, which is converted to `true` or `false`). See below for [possible expression operators](#expressionSyntax). |
| `name`        | The name of the output field; this is the field name as it will be passed to the writer, e.g. for writing a header row (in case of CSV) |
| `maxSize`     | The maximum size of the output field (in characters). This is currently not used by the CSV reader or writer, but may be useful for future plugins, such as database writers. |

**Examples:**

```xml
<Field name="FirstName">$FNAM</Field>
```
Copies (no transformation) the content of the source field `FNAM` into a target field called `FirstName`

```xml
<Field name="FullName">Concat($FNAM, Concat(" ", $LNAM))</Field>
```
Concatenates the source fields `FNAM` and `LNAM` and a space (as a string literal `" "`) and outputs that into a target field `FullName`

```xml
<LookupMaps>
	<LookupMap keyField="statusId" name="StatusLookup">
		<Source config="delim=','">file://C:\Temp\StatusMap.csv</Source>
	</LookupMap>
</LookupMaps>
...
<Field name="Status">StatusLookup($STATUS, $Description)</Field>
...
```
Looks up the `Description` field from a defined lookup with the name `StatusLookup`, using the key in the source field `STATUS`.
This requires the lookup having been defined using a `<LookupMap>` tag (see example code).

### <a name="expressionSyntax"></a>Expression syntax

Expressions can be freely combined, as long as the return types are correct. There are three different return types (currently):
Bool, String and Int (actually 64 Bit integers).

In addition to the operators below, there are three special expressions: Field names, string
literals and integer literals. All three can be used anywhere a string expression can be used (with one exception, see [Lookup](#lookup)).

A field name is given by using the dollar ($) operator: e.g. `$title`, or `$firstName`.

A string literal is defined by putting a string within double quotes, e.g. `"this is a text"`.

Integer literals are defined by simply putting numbers into the expression, like `3`, `65535` or `-1`.

#### And

And operator. Returns `true` if both parameters return true.

| What       | Type |
| ----------- | -------- |
| Syntax | `And(param1, param2)` |
| Parameter 1 | bool |
| Parameter 2 | bool |
| Return type | bool |

**Example:** `And(Contains($title, "Lord"), Contains($author, "Tolkien"))`

#### Add

Add operator. Adds two numeric expressions and returns the sum.

| What       | Type |
| ----------- | -------- |
| Syntax | `Add(param1, param2)` |
| Parameter 1 | int |
| Parameter 2 | int |
| Return type | int |

**Example:** `Add(Int($field1), Int($field2))`

#### Concat

Concatenates two strings.

| What       | Type |
| ----------- | -------- |
| Syntax | `Concat(param1, param2)` |
| Parameter 1 | string |
| Parameter 2 | string |
| Return type | string |

**Example**: `Concat($firstName, Concat(" ", $lastName))`
 

#### Contains, ContainsIgnoreCase

Checks whether parameter 1 contains parameter 2. Comes in two flavors, `Contains` which takes
casing into account, and `ContainsIgnoreCase` which doesn't.

| What       | Type |
| ----------- | -------- |
| Syntax | `Contains[IgnoreCase](param1, param2)` |
| Parameter 1 | string |
| Parameter 2 | string |
| Return type | bool |

**Example**: `ContainsIgnoreCase($companyName, "Ltd.")`


#### Divide

Divide operator. Divides two integer values (param1 / param2). Rounds down.

| What       | Type |
| ----------- | -------- |
| Syntax | `Divide(param1, param2)` |
| Parameter 1 | int |
| Parameter 2 | int |
| Return type | int |


#### EndsWith

Checks whether parameter 1 ends with parameters, returns a boolean value.
This operator ignores the case.

| What       | Type |
| ----------- | -------- |
| Syntax | `EndsWith(param1, param2)` |
| Parameter 1 | string |
| Parameter 2 | string |
| Return type | bool |

**Example**: `EndsWith($companyName, "Ltd.")`


#### Equals, EqualsIgnoreCase

Checks whether to strings are equal. Comes in two flavors, `Equals` and `EqualsIgnoreCase`.

| What       | Type |
| ----------- | -------- |
| Syntax | `Equals[IgnoreCase](param1, param2)` |
| Parameter 1 | string |
| Parameter 2 | string |
| Return type | bool |

**Example**: `Equals($firstName, "Martin")`

#### HasKey

Checks whether a lookup key is present in a lookup map with the given name. Returns a bool.

| What       | Type |
| ----------- | -------- |
| Syntax | `HasKey(lookupName, key)` |
| lookupName | string |
| key | string |
| Return type | bool |

**Example**: `If(HasKey("Status", $StatusId), Status($StatusId, $StatusText), "missing lookup")`

Checks whether the "Status" [lookup map](#lookup) has an entry for the content of the field `StatusId`. If it has,
it returns this lookup, otherwise returns a string literal `"missing lookup"`. Please note that the lookup would
cause an error if doesn't find the key in the lookup map.


#### If

Evaluates the first argument; if it evaluates to `true`, returns the second argument, otherwise
the third.

| What       | Type |
| ----------- | -------- |
| Syntax | `If(condition, param1, param2)` |
| Condition | bool |
| Parameter 1 | string |
| Parameter 2 | string |
| Return type | string |

**Example**: `If(Contains($firstName, "Martin"), "good", "bad")`


#### Int

The `Int` operator converts a string to an integer value, e.g. for use in operators needing integer
parameters. This is typically used if the source columns contain numbers as strings which need
to be used for calculations of sorts.

| What       | Type |
| ----------- | -------- |
| Syntax | `Int(parameter)` |
| parameter | string |
| Return type | int |

**Example**: `Multiply(Int($wage), 10)`

Multiplies the content of the field `wage`, interpreted as an integer value, by 10.

#### Length

Returns the length (in characters) of a string expression.

| What       | Type |
| ----------- | -------- |
| Syntax | `Length(parameter)` |
| parameter | string |
| Return type | int |


#### <a name="lookup"></a>Lookups

Lookups must be defined in the LookupMaps described above. After that, the name of the lookup
map can be used as a binary operator which returns a string value.

| What       | Type |
| ----------- | -------- |
| Syntax | `[LookupName](param1, param2)`, `[LookupName]` is defined with the `name` [attribute of the `LookupMap` tag](#lookupTag). |
| Parameter 1 | string |
| Parameter 2 | string |
| Return type | string |

**Example**:
```xml
<LookupMaps>
  <LookupMap keyField="id" name="StatusLookup">
    <Source config="delim=','">file://C:\Temp\status_mapping.csv</Source>
  </LookupMap>
</LookupMaps>
```

In the [section on the field definitions](#fields) there is a further simple example on how to use lookup maps in expressions.

**Pro tip:** Nested lookups are also allowed. Typical use cases would be string to string mappings, where the source field
and desired outcome may not be strings, but rather indexes. Example:
```xml
<Field name="Status">TargetStatus(SourceStatus($StatusId, $StatusText), $TargetText)</Field>
```
This expression first looks up a `StatusText` from the `SourceStatus` lookup map, then maps that text using the `TargetStatus`
lookup map, and subsequently outputs the `TargetText` of that map into a target field called `Status`. The transformation is thus
the following:

```
Source.StatusId --> SourceStatus.StatusText --> TargetStatus.TargetText --> Target.Status
```

#### LowerCase

Transforms a string into lower case.

| What       | Type |
| ----------- | -------- |
| Syntax | `LowerCase(param1)` |
| Parameter 1 | string |
| Return type | string |

**Example**: `LowerCase($emailAddress)`


#### Modulo

Modulo operator. Divides param1 by param2 and returns the remainder.

| What       | Type |
| ----------- | -------- |
| Syntax | `Modulo(param1, param2)` |
| Parameter 1 | int |
| Parameter 2 | int |
| Return type | int |

#### Multiply

Multiply operator. Multiplies two integer values.

| What       | Type |
| ----------- | -------- |
| Syntax | `Multiply(param1, param2)` |
| Parameter 1 | int |
| Parameter 2 | int |
| Return type | int |

#### Or

Or operator. Returns `true` if one of the parameters return true.

| What       | Type |
| ----------- | -------- |
| Syntax | `Or(param1, param2)` |
| Parameter 1 | bool |
| Parameter 2 | bool |
| Return type | bool |

**Example**: `Or(Contains($title, "Lord"), Contains($title, "Ring"))`


#### StartsWith

Checks whether parameter 1 starts with parameters, returns a boolean value.
This operator ignores the case.

| What       | Type |
| ----------- | -------- |
| Syntax | `StartsWith(param1, param2)` |
| Parameter 1 | string |
| Parameter 2 | string |
| Return type | bool |

**Example**: `StartsWith($lastName, "M")`

#### Substring

The substring operator. Takes one string and two integer parameters.

| What       | Type |
| ----------- | -------- |
| Syntax | `Substring(string, offset, length)` |
| Parameter 1 | string |
| offset | int |
| length | int |
| Return type | int |

The `substring` operator follows these rules:
* If the offset is larger than the string length, the operator returns `""`
* If the length is larger than the string length minus the offset, the operator returns the entire string from the offset on (but does not pad!)
* If the length is negative, the entire string from offset on is returned.


#### Subtract

Subtract operator. Subtracts param2 from param1 (param1-param2).

| What       | Type |
| ----------- | -------- |
| Syntax | `Subtract(param1, param2)` |
| Parameter 1 | int |
| Parameter 2 | int |
| Return type | int |

#### Trim

Trims whitespace. Removes any leading or trailing whitespace from a string.

| What       | Type |
| ----------- | -------- |
| Syntax | `Trim(param1)` |
| Parameter 1 | any |
| Return type | string |

**Example**: `Trim($someField)`


#### UpperCase

Transforms a string into upper case.

| What       | Type |
| ----------- | -------- |
| Syntax | `UpperCase(param1)` |
| Parameter 1 | string |
| Return type | string |

**Example**: `UpperCase($city)`
