# DATABASE ROLES

Go to [this link](https://www.postgresql.org/docs/current/user-manag.html) to see official information.

PostgreSQL manages database access permissions using the concept of **roles**. A role can be thought of as either a database user, or a group of database users, depending on how the role is set up.  
Roles can own database objects (for example, tables and functions) and can assign privileges on those objects to other roles to control who has access to which objects. **Furthermore, it is possible to grant membership in a role to another role, thus allowing the member role to use privileges assigned to another role.**  

**The concept of roles subsumes the concepts of “users” and “groups”.** In PostgreSQL versions before 8.1, users and groups were distinct kinds of entities, but now there are only roles. Any role can act as a user, a group, or both.

## Role Management Commands

1. Create role:  
	``` sql
	create role [rolename];
	```
	``` sql
	create role [rolename] LOGIN;
	```
	``` sql
	-- this command includes the LOGIN privilege by default.
	create user [rolename];
	```
	``` sql
	create role [rolename] password '[password_string]';
	```

	> ### Note  
	> Only roles that have the `LOGIN` attribute can be used as the initial role name for a database connection.  
	> A role with the LOGIN attribute can be considered the same as a “database user”.

2. Remove an existing role:  
	``` sql
	drop role [rolename];
	```

3. Consult existing roles/users:
	``` sql
	select * from pg_roles;
	```

	``` sql
	--this command, shows roles with LOGIN only
	select * from pg_users;
	```

4. Role Membership:  
	It is frequently convenient to group users together to ease management of privileges.  
	This way, privileges can be granted to, or revoked from, a group as a whole.  
	This approach is done by creating a role that represents the group, and then granting membership in the group role to individual user roles.  

	To set up a group role:

	1. Create the role:  
		``` sql
		create role [rolename];
		```

		Typically a role being used as a group would not have the `LOGIN` attribute, though you can set it if you  wish.

	2. Once the group role exists, you can add and remove members using the GRANT and REVOKE commands:  
		``` sql
		grant [group_role] to [rolename];
		```
		``` sql
		revoke [group_role] from [rolename];
		```


# GRANT AND REVOKE DATABASE PRIVILEGES  

Go to [this link](https://www.postgresql.org/docs/18/sql-alterdefaultprivileges.html) to see official information.

## Grant

``` sql
-- To allow user to connect to a database:
grant connect on database [database] to [rolename];
```

``` sql
-- To allow a user work in a schema:
grant usage on schema [schema_name] to [rolename];  
```

``` sql
-- To allow CRUD operations to a user:
grant select, insert, update, delete on all tables in schema public to [rolename];
```

``` sql
-- To grant select on sequences:
grant select on all sequences in schema public to [rolename];
```

### Grant default privileges  

[You can also take a look of `pg_read_all_data`, `pg_write_all_data` predefined roles.](https://www.postgresql.org/docs/current/predefined-roles.html)

``` sql
alter default privileges in schema public  
grant select, insert, update, delete on tables to [rolename];
```  

``` sql
alter default privileges for role [owner-role] in schema public  
grant select, insert, update, delete on tables to [rolename];
```  


## Revoke

``` sql
-- To revoke connect privilege (login capabilities):
revoke connect on database [database] from [rolename];
```

``` sql
-- To revoke schema privilege:
revoke usage on schema [schema_name] from [rolename];
```

``` sql
-- To revoke CRUD privilege:
revoke select, insert, update, delete on all tables in schema public from [rolename];
```


# ENABLE IAM AUTHENTICATION  

Go to [this link](https://docs.aws.amazon.com/es_es/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.DBAccounts.html) to see official information about the **user grant**.

Go to [this link](https://docs.aws.amazon.com/es_es/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.IAMPolicy.html) to see official information about the **IAM policy**.

``` sql
GRANT rds_iam TO db_userx;
```  





# AUDITORY QUERIES

---
```SQL
--To see users current user conections
select
    pid,
    usename,
    datname,
    application_name,
    client_addr,
    client_port,
    backend_start,
    state,
    state_change,
    query_start,
    now() - query_start as query_duration,
    query
from pg_stat_activity
where usename = 'root_admin'
    and pid <> pg_backend_pid()
order by backend_start desc;
```


---
``` sql
--To see users and which databses they are allowed to connect:
select 
    r.rolname  as username
    ,d.datname as database
from
	pg_database         d
	cross join pg_roles r
where
	has_database_privilege(r.rolname, d.datname, 'CONNECT') = true
	and d.datistemplate = false 
	and r.rolcanlogin   = true
	and r.rolname       = '[rolename]'
order by
	username
;
```

---
``` sql
-- To see which tables a user have grants:
select schemaname, tablename  
from pg_tables  
where
	schemaname not in ('pg_catalog', 'information_schema')  
	and has_table_privilege('[rolename]', schemaname || '.' || tablename, 'select') = true
order by tablename
;
```

---
``` sql
--To see user CRUD permissions on tables:
select 
    grantee        as rolename,
    table_schema   as schema,
    table_name     as table,
    privilege_type as CRUD
from 
    information_schema.role_table_grants 
where 
    grantee = '[rolename]' 
    and privilege_type = 'UPDATE'
;
```

---
``` sql
--To see user membership:
select 
    u.rolname as rolename,
    m.rolname as group
from
    pg_auth_members a
    join pg_roles   m on a.roleid = m.oid
    join pg_roles   u on a.member = u.oid
where
    u.rolname = '[rolename]'
;
```

---
``` sql
--To see user grants:
select has_schema_privilege('[rolename]', '[schema]', 'USAGE');
select has_table_privilege('[rolename]', '[schema].[table]', '[select|insert|update|delete]');

-- or

--to validate CRUD privileges and schema usage:
--(EXECUTE THIS QUERY PER EACH DATABASE)
WITH target_user AS (
    SELECT 'prism2' AS username
)
SELECT
    t.schemaname,
    t.tablename,
    has_table_privilege(u.username, t.schemaname || '.' || t.tablename, 'select') AS "select",
    has_table_privilege(u.username, t.schemaname || '.' || t.tablename, 'insert') AS "insert",
    has_table_privilege(u.username, t.schemaname || '.' || t.tablename, 'update') AS "update",
    has_table_privilege(u.username, t.schemaname || '.' || t.tablename, 'delete') AS "delete"
from
	pg_tables t
	CROSS JOIN target_user u
where
	t.schemaname NOT IN ('pg_catalog', 'information_schema')
	AND has_schema_privilege(u.username, t.schemaname, 'usage')
ORDER BY t.schemaname, t.tablename
;
```



# DATABASE OPERATIONS

## Rotate postresql user password

1. Create a second user with the same privileges of the original:
	```sql
	CREATE USER myuser2 WITH PASSWORD 'ChangeThisValueForASecureOne' INHERIT;
	GRANT myuser TO myuser2;
	```  

2. Update the values in AWS Secrets Manager.
3. Update the .env files in s3
4. Update services.



# DATABASE MIGRATION

Before execute this commands, ensure you have installed the required cli tools:  
- psql
- pg_dump
- pg_dupmall

Go to [this link](https://www.postgresql.org/download/) to see official information for your operating system.

1. install cli tools (ubuntu):
	``` bash
	sudo apt install -y postgresql-common
	sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh
	```

2. install the utilities
	``` bash
	sudo apt update
	sudo apt install postgresql-client
	```


## Export source data

``` bash
pg_dump -h <hostname> -p 5432 -U <username> -Fc -b -v -f <dumpfilelocation.sql> -d  <database_name>
```
Where:  

|parameter|description                                                                 |
| :-  | :-                                                                             |
|-h   | is the name of source server where you would like to migrate your database.    |
|-U   | is the name of the user present on the source server.                          |
|-Fc  | Sets the output as a custom-format archive suitable for input into pg_restore. |
|-b   | Include large objects in the dump.                                             |
|-v   | Specifies verbose mode.                                                        |
|-f   | Dump file path.                                                                |


## Create target database  

``` bash
#First, login to your target database server.
psql -h <hostname> -p 5432 -U <username> -d <database_name>
```

Where:  

|parameter|description                                                                 |
| :-  | :-                                                                             |
|-h   | is the name of target server where you would like to migrate your database.    |
|-U   | is the name of the user present on the target server.                          |
|-d   | is the name of database name present on target already.                        |  

``` bash
#Then, use the following command to create a database.
create database migrated_database;
```



## Import dump files  

``` bash
pg_restore -v -h <hostname> -U <username> -d <database_name> -j 2 <dumpfilelocation.sql>
```

Where:  

|parameter              |description                                                                              |
| :-                    | :-                                                                                      |
|-h                     | is the name of target server where you would like to migrate your database.             |
|-U                     | is the name of the user present on the target server.                                   |
|-d                     | is the name of database name present on target already.                                 |
|<dumpfilelocation.sql> | is the dump file that was created to generate the script of the database using pg_dump. |



## Migrate database roles and users  

### Export  

``` bash
pg_dumpall -U <username> -h <hostname>  -f <dumpfilelocation.sql> --no-role-passwords -g
```  
where:  

|parameter | description                                                                 |
|:-        |:-                                                                           |
|-h        | is the name of source server where you would like to migrate your database. |
|-U        | is the name of the user present on the source server.                       |
|-f        | Dump file path.                                                             |
|-g        | Dump only global objects (roles and tablespaces), no databases.             |


### Import  

``` bash
psql -h <hostname> -U <username> -d <database_name> -f <dumpfilelocation.sql>
```  

where:  

|parameter | description                                                                 |
|:-        |:-                                                                           |
|-h        | is the name of target server where you would like to migrate your database. |
|-U        | is the name of the user present on the target server.                       |
|-d        | is the name of database name present on target already.                     |
|-f        | Dump file path.                                                             |


