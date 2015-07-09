# Config File Documentation

The configuration of no-frills-transformation takes place using an XML file. NFT uses an XSD to validate the input; the XSD can be found in the [source control](https://github.com/Haufe-Lexware/haufe.no-frills-transformation/blob/master/src/NoFrillsTransformation/NoFrillsTransformation/Config/Config.xsd); if you have an XML editor which can take advantage of XSD files, it is highly recommended to put the XSD in a location where it can read it, and validate the configuration files upfront.

Table of content:

* [Basic Configuration](#basic)
* [Using Command Parameters](#parameters)
* [Source Definition](#source)
* [Target Definition](#target)
* [Source Transformation Definition](#transformation)
* [Mapping Definition](#mapping)
* [Include Files](#include)
* [Lookup Map Definition](#lookup)
* [Custom Operators Definition](#custom)
* [Source Filter Definition](#filter)

<a name="basic"/>
## Basic Configuration

The most basic configuration file looks as follows:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Transformation xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                xsi:schemaLocation="http://haufe.com Config.xsd">

  <Source config="[source config]">[source]</Source>
  <Target config="[target config]">[target]</Target>

  <Mappings>
    <Mapping>
      <Fields>
        <Field name="[field name1]">[field1 expression]</Field>
        <Field name="[field name2]">[field2 expression]</Field>
        ...
      </Fields>
    </Mapping>
  </Mappings>
</Transformation>
```

NFT reads from one source, writes to one target, using the given field definitions and expressions.

The syntax of the `<Source>` and `<Target>` tags depend on the data source which is to be used, which in turn is depending on the [[Plugin|Plugin Documentation]], so see there for more information on how to read data from various sources.

<a name="parameters"/>
## Using Command Line Parameters

In almost any tag content or attribute, command line parameters may be used. Command line parameters are given with the `NoFrillsTransformation.exe` command line in the following form: `parameter=value`. Example:

```
C:\Temp> NoFrillsTransformation.exe my_transform.xml source=this_file.csv
```

Inside the configuration file, the parameter can be referenced using the `§parameter§` notation, for the above example `§source§`; an example for a source tag making use of a parameter can look as follows:

```xml
<Source config="delim=';'">file://..\..\input\§source§</Source>
```

The content of the parameter is replaced into the source URL in this case. The replacement of the parameters takes place very early in the process, so that it's safe to use parameters as part of file references, as in this case.

<a name="source"/>
## Source Definition

There are two different tags that may be used for defining a data source for NFT:

For a single source (pattern), use:

```xml
<Source>...</Source>
```

or, for multiple sources (source patterns), use:

```xml
<Sources>
  <Source>...</Source>
  ...
</Sources>
```

### Defining a single source

The normal case is that the data source consists of a single `<Source>` tag. The data will be read out of the defined data source:

```xml
<Source config="[configuration]">[prefix://][location]</Source>
```

The `configuration` is passed to the plugin, which in turn is selected using the `prefix` URI notation. See the [[Plugin Documentation]] for the concrete syntax for the supported data sources (like CSV). Examples for prefixes are `file://`, `sqlite://`, or `soql://` (for Salesforce queries).

Depending on the data source, the `configuration` can be a reference to a configuration file (this is the case for the Salesforce and SAP plugins), in other cases it's a configuration string.

### Defining multiple sources

Instead of using just a single `<Source>` tag, multiple `<Source>` tags can be used within a containing `<Sources>` tag, like this:

```xml
<Sources>
  <Source config="[configuration1]">[prefix1://][location1]</Source>
  <Source config="[configuration2]">[prefix2://][location2]</Source>
  ...
</Sources>
```

The sources will be read sequentially in the order of appearance in the configuration file.

**Some notes**:

* The data sources do not have to be of the same type; e.g. you can read from an SQL source first, then from a CSV file.
* The source fields must match from the data sources! Different sets of field names are not supported. The field names are always read from the *first* data source defined.
* You cannot both use `<Source>` and `<Sources>` at the top level in the configuration (this will render an error).

### Defining Sources using Wild Cards

For all data source plugins reading files (i.e. using the `file://` prefix), foremost this applies to the [[CSV Reader]], you may use wild cards (`*` and `?`) in the `location` definition. Example:

```xml
<Source config="delim=';'">file://my_table_??.csv</Source>
```

This will find all files matching the `my_table_??.csv` search pattern and create source readers for all of them (in the order they are found by the enumeration algorithm). This may be in alphabetic order.

Wildcards can be used in both cases: Single source and multiple source.

<a name="target"/>
## Target Definition

Currently, only a single target can be defined:

```xml
<Target config="[configuration]">[prefix://][location]</Target>
```

The logic behind the placeholders are the same as for the [Source tag](#source). What has to be passed in depends on the [[Plugin Configuration|Plugin Documentation]], so see there.

<a name="transformation"/>
## Source Transformation Definition

A Source Transformation is defined as follows:

```xml
<SourceTransform>
  <Transform config="[configuration]">[prefix://][location]</Transform>
  <Parameters>
    <Parameter name="[param name]">[parameter expression]</Parameter>
    ...
  </Parameter>
  <Settings>
    <Setting name="[setting name]">[setting value]</Setting>
    ...
  </Settings>
</SourceTransform>
```

The `<Transform>` tag uses the same logic as the [source tag](#source), applied to the available transformers (see [[Plugin Documentation]] for a list of available transformers out of the box). How these values are interpreted is up to the plugin.

Follows a list of parameters which are used for calling the transformation. All parameters are treated as [[Expressions|Expression Syntax]], which are - for each source record - evaluated and passed on to the transformation.

In contrast the the expressions used for the parameters, the `<Setting>` tags are not at all defined in neither usage nor content by the NFT framework. This is up to the Plugin to define which types of settings are supported and which effects they have.

Using a transformation can be a very powerful tool; the [[SAP Transformer]] can for example be used to call an RFC with parameters from the data source, and pass on the result into the following [mapping](#mapping).

<a name="mapping"/>
## Mapping Definition

The mapping of the output fields takes place inside the following XML structure:

```xml
<Mappings>
  <Mapping>
    <Fields>
      <Field name="[field name]" [config="[field config]"]>[field expression]</Field>
      ...
    </Fields>
  </Mapping>
</Mappings>
```

This suggests that there may exist multiple mappings for one configuration file. This is currently not true; only one single mapping may currently exist.

The parameters of the field definition are as follows:

* Attribute `name` - `field name`: required attribute which defines the field name in the target. This may currently **not** contain [command line parameters](#parameters).
* Attribute `config` - `field config`: optional attribute which does not have a pre-defined semantics. The target writer (see [[Plugin Configuration]]) may use this as additional information to achieve certain effects; e.g. the Salesforce Writer uses this to signalize that an external ID is to be used for referencing Lookup types
* `field expression`: An [[Expression|Expression Syntax]] defining the content of the field in the output target. This can be a [source](#source) field, a [transformation](#transformation) output field, and/or a combination, i.e. an arbitrary expression.

Example:
```xml
<Field name="FirstName">$FirstName</Field>
<Field name="LastName">$LastName</Field>
<Field name="FullName">Concat(Concat($FirstName, " "), $LastName)</Field>
```

This simple transformation outputs three fields from two source fields (`$FirstName` and `$LastName`); the first and last names are simply copied from the source using the field operator, the `FullName` uses an expression using the [[Concat Operator]]. 

<a name="include"/>
## Include Files

For recurring [lookup maps](#lookup) and [custom operators](#custom), it is useful to create include files. Any valid configuration file (according to the XSD) can be used as an include file:

```xml
<Includes>
  <Include>[include config file]</Include>
  ...
</Includes>
```

The following tags are evaluated for include files:

* [Lookup maps](#lookup)
* [Custom operators](#custom)

Any other tags in the include configuration file are ignored, especially source and target definitions.

### Pro-tip

It is sometimes convenient to create include files for the most usual lookup maps, which sometimes tend to be used repeatedly for transformations.

<a name="lookup"/>
## Lookup Maps Definition

<a name="custom"/>
## Custom Operators Definition

See [[Using Custom Operators]].

<a name="filter"/>
## Source Filters Definition

See also [[Filter Operators]].
