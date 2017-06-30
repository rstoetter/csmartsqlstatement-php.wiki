Method AddWhereClause( )
-----
```
 public   mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::AddWhereClause(string $str_clause)
```
* Namespace : rstoetter\cSmartSqlStatement
* Class name: [cSmartSqlStatement](rstoetter-cSmartSqlStatement-cSmartSqlStatement)
* This method is defined by [rstoetter\cSmartSqlStatement\cSmartSqlStatement](rstoetter-cSmartSqlStatement-cSmartSqlStatement)

The method AddWhereClause( ) adds a new WHERE clause to the existing WHERE with the operator AND
The whole statement will be rescanned

Example:
$obj_sql_statement = new cSmartSqlStatement(&#039;select&#039;);
$query = &quot;select * from tbl where x= 5 and z = sqrt( v ) &quot;;
$obj_sql_statement-&gt;ScanStatement( $query );
$obj_sql_statement-&gt;AddWhereClause( &#039;( c = &quot;123&quot; OR d = 25 OR h = gf) &#039; );      *



#### Arguments
* $str_clause **string** - &lt;p&gt;the WHERE elements to add&lt;/p&gt;





