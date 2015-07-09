# Config File Documentation

The configuration of no-frills-transformation takes place using an XML file. NFT uses an XSD to validate the input; the XSD can be found in the [source control](https://github.com/Haufe-Lexware/haufe.no-frills-transformation/blob/master/src/NoFrillsTransformation/NoFrillsTransformation/Config/Config.xsd); if you have an XML editor which can take advantage of XSD files, it is highly recommended to put the XSD in a location where it can read it, and validate the configuration files upfront.

Table of content:

* [Basic Configuration](#basic)
* [Using Command Parameters](#parameters)
* [Source Definition](#source)
* [Target Definition](#target)
* [Transformation Definition](#transformation)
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
                xsi:schemaLocation="http://haufe.com ../src/ Config.xsd">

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

The syntax of the `<Source>` and `<Target>` tags depend on the data source which is to be used, which in turn is depending on the [[Plugin Configuration]], so see there for more information on how to read data from various sources.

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

* `<Source>...</Source>`
* `<Sources><Source>...</Source></Sources>`

### Definition a single source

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

### Defining Sources using Wild Cards

For all data source plugins reading files (i.e. using the `file://` prefix), foremost this applies to the [[CSV Reader]], you may use wild cards (`*` and `?`) in the `location` definition. Example:

```xml
<Source config="delim=';'">file://my_table_??.csv</Source>
```

This will find all files matching the `my_table_??.csv` search pattern and create source readers for all of them (in the order they are found by the enumeration algorithm). This may be in alphabetic order.

<a name="target"/>
## Target Definition


<a name="transformation"/>
## Transformation Definition

<a name="mapping"/>
## Mapping Definition

<a name="include"/>
## Include Files

<a name="lookup"/>
## Lookup Maps Definition

<a name="custom"/>
## Custom Operators Definition

<a name="filter"/>
## Source Filters Definition