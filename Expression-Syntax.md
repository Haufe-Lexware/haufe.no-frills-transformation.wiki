# Expression Types

For an "Expression" in NFT, there exist the following types of expression (and sub-expression) types:

* [Fields](#fields): The `$` operator
* [String literals](#strings): The double quote `""` operator
* [Integer literals](#ints)
* [Operators](#operators)
* [Custom Operators](#custom)
* [Parameters](#parameters): The `%` operator

Any expression has (a) a list of input parameter types, and (b) a return type. The supported data types are currently only the following:

* Strings: `string`
* Integer values: `int`
* Boolean values: `bool`

Some operators support an arbitrary input type, which in code is denominated as an `any` type. These are usually the operators which operate on `string` parameters. The types `int` and `bool` are automatically converted to their string representations in case passed into such an operator.

## Data Type checking

The expression parser and evaluator will perform a simple type check on input parameters. Depending on the use of the expression, it will also be checked if the return type of the expression matches its use in the configuration file. **Examples**:

* For a [[field|Config File Documentation]] definition, the return type can be of any type, but will be converted to string before passing to the writer instance
* For a [[source filter definition|Config File Documentation#filters]], the return type of the top expression must be a `bool`.

## Expression Language

The NFT expression language is, except for the [string literals](#strings) and the [integer literals](#ints) a pure **prefix** language, which means that operators on parameters are **always** noted in front of a parameter list.

There are (currently) no infix operators as `+` or `-`. String concatenations have to be formulated using the [[Concat Operator]], and `int` additions or subtractions using the [[Add|Add Operator]] and [[Subtract Operator]]s.

The number of parameters of an operator is (currently) a fixed number which is documented in the [[Operator Documentation]]. There are no operators which have a variable number of parameters.

**Examples**:

| Use Case | Expression |
|----------|------------|
| Concatenating first and last name with a blank in the middle | `Concat(Concat($FirstName, " "), "$LastName)` |
| Create an email address, if both first name and last name are present | `If(And(Not(IsEmpty($FirstName))), Not(IsEmpty($LastName)))), Concat(Concat(Concat($FirstName, "."), $LastName), "@mydomain.com"), "")` |
| Lookup a key in a lookup table, if present | `If(HasKey("MyLookup", $Key), MyLookup($Key, $Value), "<undefined>")` |

<a name="fields" />
## The Field operator `$`

<a name="strings" />
## Using String literals

<a name="ints" />
## Using Integer literals

<a name="operators" />
## Using operators

<a name="custom" />
## Using custom operators

Custom operators are treated in exactly the same way as normal operators are. For an extensive documentation of custom operators, see [[Using Custom Operators]].

<a name="parameters" />
## Parameters

For the sake of completeness, the parameter operator `%` is mentioned on this page. The parameter operator can only be used within custom operators for reference to the input parameter of a custom operator.

See [[Using Custom Operators]] for more information.

**Example**:

```xml
<CustomOperator name="MakeEMail" paramCount="3" returnType="string"/>
  <Parameters>
    <Parameter name="firstName" type="string" />
    <Parameter name="lastName" type="string" />
    <Parameter name="domain" type="string" />
  </Parameters>
  <Switch>
    <!-- Sanity check of input parameters -->
    <Case condition="IsEmpty(%firstName)">""</Case>
    <Case condition="IsEmpty(%lastName)">""</Case>
    <Case condition="IsEmpty(%domain)">""</Case>
    <!-- Now string together the EMail address -->
    <Otherwise>Concat(Concat(Concat(Concat(%firstName, "."), %lastName), "@"), %domain)</Otherwise>
  </Switch>
</CustomOperator>
```

This function may then be called in a field definition, for example as follows:

```xml
<Field name="email">MakeEMail($FirstName, $LastName, "mydomain.com")</Field>
```
