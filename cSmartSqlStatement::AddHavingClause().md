Method AddHavingClause( )
-----
```
 public   mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::AddHavingClause(string $str_having)
```
* Namespace : rstoetter\cSmartSqlStatement
* Class name: [cSmartSqlStatement](rstoetter-cSmartSqlStatement-cSmartSqlStatement)
* This method is defined by [rstoetter\cSmartSqlStatement\cSmartSqlStatement](rstoetter-cSmartSqlStatement-cSmartSqlStatement)

The method AddHavingClause( ) adds a new HAVING clause to the existing HAVING
The whole statement will be rescanned

Example:
 $obj_sql_statement = new cSmartSqlStatement(&#039;select&#039;);
 $query = &quot;select * from tbl group by a, b having h=5 *  12 / w  limit 12&quot;;
 $obj_sql_statement-&gt;ScanStatement( $query );
 $obj_sql_statement-&gt;AddHavingClause( &#039;( x = sqrt(a) , s = 17 , z=o)&#039; );



#### Arguments
* $str_having **string** - &lt;p&gt;the HAVING elements to add&lt;/p&gt;





