# Config File Documentation

The configuration of no-frills-transformation takes place using an XML file. NFT uses an XSD to validate the input; the XSD can be found in the [source control](https://github.com/Haufe-Lexware/haufe.no-frills-transformation/blob/master/src/NoFrillsTransformation/NoFrillsTransformation/Config/Config.xsd); if you have an XML editor which can take advantage of XSD files, it is highly recommended to put the XSD in a location where it can read it, and validate the configuration files upfront.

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
        <Field name="[field name2]">[field2 expression</Field>
        ...
      </Fields>
    </Mapping>
  </Mappings>
</Transformation>
```
