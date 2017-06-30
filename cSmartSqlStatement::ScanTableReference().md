Method ScanTableReference( )
-----
```
 private   string rstoetter\cSmartSqlStatement\cSmartSqlStatement::ScanTableReference(boolean $check_join)
```
* Namespace : rstoetter\cSmartSqlStatement
* Class name: [cSmartSqlStatement](rstoetter-cSmartSqlStatement-cSmartSqlStatement)
* This method is defined by [rstoetter\cSmartSqlStatement\cSmartSqlStatement](rstoetter-cSmartSqlStatement-cSmartSqlStatement)

The method ScanTableReference( ) scans the actual query string and returns the next table reference which is in the buffer

table_reference:
   table_factor
 | join_table


Example:



#### Arguments
* $check_join **boolean** - &lt;p&gt;if true, then ScanTableReference( ) tries to resolve joins, too. It defaults to true.&lt;/p&gt;


#### Returns
    string the table reference or an empty string




