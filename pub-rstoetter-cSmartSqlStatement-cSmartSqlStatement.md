rstoetter\cSmartSqlStatement\cSmartSqlStatement - of API Reference pub
-------


* Class name: cSmartSqlStatement
* Namespace: rstoetter\cSmartSqlStatement









## properties of class cSmartSqlStatement
----------


*   public [cSmartSqlStatement::$m_clean_query](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_clean_query)
*   public [cSmartSqlStatement::$m_extra](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_extra)
*   public [cSmartSqlStatement::$m_field_len](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_field_len)
*   public [cSmartSqlStatement::$m_field_start](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_field_start)
*   public [cSmartSqlStatement::$m_group_by_len](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_group_by_len)
*   public [cSmartSqlStatement::$m_group_by_start](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_group_by_start)
*   public [cSmartSqlStatement::$m_group_by_token_start](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_group_by_token_start)
*   public [cSmartSqlStatement::$m_having_len](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_having_len)
*   public [cSmartSqlStatement::$m_having_start](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_having_start)
*   public [cSmartSqlStatement::$m_having_token_start](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_having_token_start)
*   public [cSmartSqlStatement::$m_limit_count](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_limit_count)
*   public [cSmartSqlStatement::$m_limit_from](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_limit_from)
*   public [cSmartSqlStatement::$m_limit_len](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_limit_len)
*   public [cSmartSqlStatement::$m_limit_start](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_limit_start)
*   public [cSmartSqlStatement::$m_limit_token_start](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_limit_token_start)
*   public [cSmartSqlStatement::$m_order_by_len](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_order_by_len)
*   public [cSmartSqlStatement::$m_order_by_start](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_order_by_start)
*   public [cSmartSqlStatement::$m_order_by_token_start](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_order_by_token_start)
*   public [cSmartSqlStatement::$m_table_len](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_table_len)
*   public [cSmartSqlStatement::$m_table_start](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_table_start)
*   public [cSmartSqlStatement::$m_where_len](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_where_len)
*   public [cSmartSqlStatement::$m_where_start](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_where_start)
*   public [cSmartSqlStatement::$m_where_token_start](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A%24m_where_token_start)

## methods of class cSmartSqlStatement
-------

* [cSmartSqlStatement::AddField()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AAddField())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::AddField(string $new_field)
```
* [cSmartSqlStatement::AddGroupByClause()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AAddGroupByClause())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::AddGroupByClause(string $str_clause)
```
* [cSmartSqlStatement::AddHavingClause()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AAddHavingClause())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::AddHavingClause(string $str_having)
```
* [cSmartSqlStatement::AddOrderByClause()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AAddOrderByClause())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::AddOrderByClause(string $str_clause)
```
* [cSmartSqlStatement::AddTable()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AAddTable())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::AddTable(string $table_name)
```
* [cSmartSqlStatement::AddWhereClause()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AAddWhereClause())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::AddWhereClause(string $str_clause)
```
* [cSmartSqlStatement::Dump()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3ADump())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::Dump(boolean $ausgiebig)
```
* [cSmartSqlStatement::GetField()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetField())
```
      public  string rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetField(integer $index)
```
* [cSmartSqlStatement::GetFieldCount()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetFieldCount())
```
      public  integer rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetFieldCount()
```
* [cSmartSqlStatement::GetFields()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetFields())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetFields(array $ary)
```
* [cSmartSqlStatement::GetFieldsAsString()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetFieldsAsString())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetFieldsAsString(string $str)
```
* [cSmartSqlStatement::GetFirstTableName()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetFirstTableName())
```
      public  string rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetFirstTableName()
```
* [cSmartSqlStatement::GetGroupByClause()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetGroupByClause())
```
      public  string rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetGroupByClause()
```
* [cSmartSqlStatement::GetHavingClause()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetHavingClause())
```
      public  string rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetHavingClause()
```
* [cSmartSqlStatement::GetLimitClause()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetLimitClause())
```
      public  string rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetLimitClause()
```
* [cSmartSqlStatement::GetLimits()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetLimits())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetLimits(string $from, string $count)
```
* [cSmartSqlStatement::GetLimitsClause()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetLimitsClause())
```
      public  string rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetLimitsClause()
```
* [cSmartSqlStatement::GetOrderByClause()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetOrderByClause())
```
      public  string rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetOrderByClause()
```
* [cSmartSqlStatement::GetStatement()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetStatement())
```
      public  string rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetStatement()
```
* [cSmartSqlStatement::GetStatementHTML()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetStatementHTML())
```
      public  string rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetStatementHTML(\rstoetter\cSmartSqlStatement\string $msg)
```
* [cSmartSqlStatement::GetTableAliases()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetTableAliases())
```
      public  array rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetTableAliases()
```
* [cSmartSqlStatement::GetTableCount()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetTableCount())
```
      public  integer rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetTableCount()
```
* [cSmartSqlStatement::GetTableDeclaration()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetTableDeclaration())
```
      public  string rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetTableDeclaration(\rstoetter\cSmartSqlStatement\int $index)
```
* [cSmartSqlStatement::GetTableNameClause()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetTableNameClause())
```
      public  string rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetTableNameClause()
```
* [cSmartSqlStatement::GetTableNames()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetTableNames())
```
      public  array rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetTableNames(boolean $remove_AS)
```
* [cSmartSqlStatement::GetWhereClause()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AGetWhereClause())
```
      public  string rstoetter\cSmartSqlStatement\cSmartSqlStatement::GetWhereClause()
```
* [cSmartSqlStatement::IsDistinct()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AIsDistinct())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::IsDistinct()
```
* [cSmartSqlStatement::IsExtraOption()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AIsExtraOption())
```
      public  boolean rstoetter\cSmartSqlStatement\cSmartSqlStatement::IsExtraOption(string $extra_option)
```
* [cSmartSqlStatement::IsFieldAlias()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AIsFieldAlias())
```
      public  boolean rstoetter\cSmartSqlStatement\cSmartSqlStatement::IsFieldAlias(string $identifier)
```
* [cSmartSqlStatement::RemoveWhereClause()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3ARemoveWhereClause())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::RemoveWhereClause()
```
* [cSmartSqlStatement::Reset()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AReset())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::Reset(string $query_type)
```
* [cSmartSqlStatement::ScanStatement()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AScanStatement())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::ScanStatement(string $sql_statement, string|null $query_type)
```
* [cSmartSqlStatement::SetDebugLevel()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3ASetDebugLevel())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::SetDebugLevel(integer $level)
```
* [cSmartSqlStatement::SetDistinct()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3ASetDistinct())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::SetDistinct()
```
* [cSmartSqlStatement::SetExtra()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3ASetExtra())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::SetExtra(string $extra)
```
* [cSmartSqlStatement::SetExtraIdentifier()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3ASetExtraIdentifier())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::SetExtraIdentifier(string $str)
```
* [cSmartSqlStatement::SetExtraStartIdentifier()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3ASetExtraStartIdentifier())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::SetExtraStartIdentifier(string $str)
```
* [cSmartSqlStatement::SetFields()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3ASetFields())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::SetFields(mixed $ary)
```
* [cSmartSqlStatement::SetGroupByClause()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3ASetGroupByClause())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::SetGroupByClause(string $str_group_by)
```
* [cSmartSqlStatement::SetHavingClause()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3ASetHavingClause())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::SetHavingClause(string $str_having)
```
* [cSmartSqlStatement::SetLimitClause()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3ASetLimitClause())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::SetLimitClause(mixed $ary)
```
* [cSmartSqlStatement::SetLimits()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3ASetLimits())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::SetLimits(string $from, string $count)
```
* [cSmartSqlStatement::SetOrderByClause()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3ASetOrderByClause())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::SetOrderByClause(string $str_order_by)
```
* [cSmartSqlStatement::SetTableNames()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3ASetTableNames())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::SetTableNames(mixed $ary)
```
* [cSmartSqlStatement::SetWhereClause()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3ASetWhereClause())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::SetWhereClause(string $str_where)
```
* [cSmartSqlStatement::StringFoundIn()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3AStringFoundIn())
```
      public  static  boolean rstoetter\cSmartSqlStatement\cSmartSqlStatement::StringFoundIn(string $cmp)
```
* [cSmartSqlStatement::_construct()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A_construct())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::_construct(string $sql_type)
```
* [cSmartSqlStatement::_destruct()](pub-rstoetter-cSmartSqlStatement-cSmartSqlStatement%3A%3A_destruct())
```
      public  mixed rstoetter\cSmartSqlStatement\cSmartSqlStatement::_destruct()
```
