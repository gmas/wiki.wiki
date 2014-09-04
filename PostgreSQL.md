### create table statement 
```
pg_dump -t 'table_name' db_name --schema-only
```

### convert PG dump file to sql
```
pg_restore file.dump > file.sql
```

