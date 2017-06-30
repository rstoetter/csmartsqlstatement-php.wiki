Method SetHavingClause( )
-----
```
 public   mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::SetHavingClause(string $str_having)
```
* Namespace : rstoetter\cSmartSqlStatement
* Class name: [cSmartSqlStatement](rstoetter-cSmartSqlStatement-cSmartSqlStatement)
* This method is defined by [rstoetter\cSmartSqlStatement\cSmartSqlStatement](rstoetter-cSmartSqlStatement-cSmartSqlStatement)

The method SetHavingClause( ) sets a new HAVING clause
The whole statement will be rescanned

Example:
$obj_sql_statement = new cSmartSqlStatement(&#039;select&#039;);
$query = &quot;select * from tbl where x= 5 and z = sqrt( v ) &quot;;
$obj_sql_statement-&gt;ScanStatement( $query );
$obj_sql_statement-&gt;SetHavingClause( &#039;( c = &quot;123&quot; OR d = 25 OR h = gf) &#039; );      *



#### Arguments
* $str_having **string** - &lt;p&gt;the new HAVING&lt;/p&gt;





