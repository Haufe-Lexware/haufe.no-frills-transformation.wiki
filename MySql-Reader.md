## Reading data from a MySql data base

In order to read data from a MySql database, use the following source definition:

```xml
<Source config="[configuration]">mysql://[SQL query]</Source>
```

Any SQL query which is supported by MySql can be passed into the `SQL Query` parameter. All resulting fields will be interpreted as strings.

For the `configuration`, there are two possibilities:
* Using a connection string directly
* Using a connection string which is located in a text file

### Using a connection string directly

Pass the connection string directly into the `configuration` of the source tag:

```xml
<Source config="Server=localhost;Database=myDataBase;Uid=myUsername;Pwd=myPassword;">mysql://select * from MyTable where wage &gt; 1000</Source>
```

[[Parameters|Config File Documentation#parameters]] can be used inside the connection string, if needed.

Please note the use the substitution of the greater (&gt;, `&gt;`) operator in the SQL query (needed for XML compliance).

### Using a connection string inside a text file

In order to read the connection string from a file, use the following syntax (using the `@` character):

```xml
<Source config="@mysql_connection.txt">mysql://select * from MyTable where wage &gt; 1000</Source>
```

Sample content of the `mysql_connection.txt` file, also using a [[parameter|Config File Documentation#parameters]] (`§env§`):

```
Server=§env§;Database=myDataBase-§env§;Uid=myUsername;Pwd=myPassword;
```

### Sample Connection Strings

See https://www.connectionstrings.com/mysql/
