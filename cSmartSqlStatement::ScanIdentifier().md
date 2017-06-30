Method ScanIdentifier( )
-----
```
 private   string rstoetter\cSmartSqlStatement\cSmartSqlStatement::ScanIdentifier(boolean $begradigen, boolean $punkteinlesen, boolean $scan_for_alias)
```
* Namespace : rstoetter\cSmartSqlStatement
* Class name: [cSmartSqlStatement](rstoetter-cSmartSqlStatement-cSmartSqlStatement)
* This method is defined by [rstoetter\cSmartSqlStatement\cSmartSqlStatement](rstoetter-cSmartSqlStatement-cSmartSqlStatement)

The method ScanIdentifier( ) scans the actual query string and returns the next identifier

Example:



#### Arguments
* $begradigen **boolean** - &lt;p&gt;If true, then return the identifier in uppercase characters. Defaults to false.&lt;/p&gt;
* $punkteinlesen **boolean** - &lt;p&gt;If true, then qualifying points (&#039;.&#039;) are valid characters for the identifier. Defaults to false.&lt;/p&gt;
* $scan_for_alias **boolean** - &lt;p&gt;If true, then a trailing alias will returned as well. Defaults to true. Not programmed yet!&lt;/p&gt;


#### Returns
    string the identifier or an empty string




