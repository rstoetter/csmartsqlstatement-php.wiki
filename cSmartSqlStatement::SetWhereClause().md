Method SetWhereClause( )
-----
```
 public   mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::SetWhereClause(string $str_where)
```
* Namespace : rstoetter\cSmartSqlStatement
* Class name: [cSmartSqlStatement](rstoetter-cSmartSqlStatement-cSmartSqlStatement)
* This method is defined by [rstoetter\cSmartSqlStatement\cSmartSqlStatement](rstoetter-cSmartSqlStatement-cSmartSqlStatement)

The method SetWhereClause( ) sets a new WHERE clause
The whole statement will be rescanned

Example:
$obj_sql_statement = new cSmartSqlStatement(&#039;select&#039;);
$query = &quot;select * from tbl where x= 5 and z = sqrt( v ) &quot;;
$obj_sql_statement-&gt;ScanStatement( $query );
$obj_sql_statement-&gt;SetGroupByClause( &#039;( c = &quot;123&quot; OR d = 25 OR h = gf) &#039; );      *



#### Arguments
* $str_where **string** - &lt;p&gt;the new WHERE&lt;/p&gt;





