### Roles
```sql
#Create role with login privileges
CREATE ROLE role_name WITH LOGIN;
#Add superuser privilege to role
ALTER ROLE role_name WITH superuser;
```

### dump with create table statement 
```
pg_dump -t 'table_name' db_name --schema-only
```

### convert PG dump file to sql
```
pg_restore file.dump > file.sql
```

### show Enum type values
```
SELECT enum_range(NULL::myenum)
```

