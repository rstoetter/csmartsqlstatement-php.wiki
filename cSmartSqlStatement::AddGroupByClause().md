Method AddGroupByClause( )
-----
```
 public   mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::AddGroupByClause(string $str_clause)
```
* Namespace : rstoetter\cSmartSqlStatement
* Class name: [cSmartSqlStatement](rstoetter-cSmartSqlStatement-cSmartSqlStatement)
* This method is defined by [rstoetter\cSmartSqlStatement\cSmartSqlStatement](rstoetter-cSmartSqlStatement-cSmartSqlStatement)

The method AddGroupByClause( ) adds a new GROUP BY clause to the existing GROUP BY
The whole statement will be rescanned

Example:

$obj_sql_statement = new cSmartSqlStatement(&#039;select&#039;);
$query = &quot;select * from tbl group by a, b &quot;;
$obj_sql_statement-&gt;ScanStatement( $query );
$obj_sql_statement-&gt;AddGroupByClause( &#039;  x, y, z  &#039; );



#### Arguments
* $str_clause **string** - &lt;p&gt;the GROUP BY elements to add&lt;/p&gt;





