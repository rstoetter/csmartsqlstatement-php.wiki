Method SetOrderByClause( )
-----
```
 public   mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::SetOrderByClause(string $str_order_by)
```
* Namespace : rstoetter\cSmartSqlStatement
* Class name: [cSmartSqlStatement](rstoetter-cSmartSqlStatement-cSmartSqlStatement)
* This method is defined by [rstoetter\cSmartSqlStatement\cSmartSqlStatement](rstoetter-cSmartSqlStatement-cSmartSqlStatement)

The method SetOrderByClause( ) sets a new ORDER BY clause
The whole statement will be rescanned

Example:
$obj_sql_statement = new cSmartSqlStatement(&#039;select&#039;);
$query = &quot;select * from tbl where x= 5 and z = sqrt( v ) &quot;;
$obj_sql_statement-&gt;ScanStatement( $query );
$obj_sql_statement-&gt;SetOrderBy( &#039;c desc,d&#039; );      *



#### Arguments
* $str_order_by **string** - &lt;p&gt;the new ORDER BY&lt;/p&gt;





