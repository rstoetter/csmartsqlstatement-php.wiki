Method AddOrderByClause( )
-----
```
 public   mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::AddOrderByClause(string $str_clause)
```
* Namespace : rstoetter\cSmartSqlStatement
* Class name: [cSmartSqlStatement](rstoetter-cSmartSqlStatement-cSmartSqlStatement)
* This method is defined by [rstoetter\cSmartSqlStatement\cSmartSqlStatement](rstoetter-cSmartSqlStatement-cSmartSqlStatement)

The method AddOrderByClause( ) adds a new ORDER BY clause to the existing ORDER BY
The whole statement will be rescanned

Example:
 $obj_sql_statement = new cSmartSqlStatement(&#039;select&#039;);
 $query = &quot;select * from tbl order by a, b asc &quot;;
 $obj_sql_statement-&gt;ScanStatement( $query );
 $obj_sql_statement-&gt;AddOrderByClause( &#039; h, s asc&#039; );



#### Arguments
* $str_clause **string** - &lt;p&gt;the ORDER BY elements to add&lt;/p&gt;





