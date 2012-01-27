Some of the functionality implemented by [Extender](Extender) will require session variables.

For example, by default the auditing and history table functions can only know the database username and the IP address of the database client making changes. However, many web applications use a single database user to connect to the database and have a different application-level username that indicates the user initiating the transaction. Similarly, the web server will know the IP address of the client browser.

Auditing will be better if the database client (i.e. the web application) can make this information available to the database to be stored in session variables. That way the audit functions, e.g. get_audit_user() can return the SESSION_USER by default, but can also access the application-level username if it has been set by the application.

Normally a web application will set this information by calling a registration function immediately after connecting to the database.

The implementation of session variables used by [Extender](Extender) relies on *PL/Python* being available. For *Postgresql 9.1*+ installations *dbextend* can generate the `CREATE EXTENSION plpythonu` SQL command necessary to install Python. For earlier versions, the language must be installed manually from the operating system shell using `createlang plpythonu dbname`. *dbextend* will check that *plpythonu* is available and will raise an error if it is not available but functionality requiring session variables has been defined in the yaml file.

The following plpythonu functions are required to implement session variables and will be generated automatically by  *dbextend* when required:

```sql
CREATE FUNCTION example_schema.set_session_variable(var_name character varying, var_value character varying)
  RETURNS void AS
$BODY$
GD[var_name] = var_value
$BODY$
  LANGUAGE plpythonu VOLATILE
  COST 100;
ALTER FUNCTION example_schema.set_session_variable(character varying, character varying) OWNER TO example_schema;
REVOKE EXECUTE ON FUNCTION example_schema.set_session_variable(character varying, character varying) FROM public;

CREATE OR REPLACE FUNCTION example_schema.get_session_variable(var_name character varying)
  RETURNS character varying AS
$BODY$
return GD[var_name]
$BODY$
  LANGUAGE plpythonu VOLATILE
  COST 100;
ALTER FUNCTION example_schema.get_session_variable(character varying) OWNER TO example_schema;
REVOKE EXECUTE ON FUNCTION example_schema.get_session_variable(character varying) FROM public;

CREATE OR REPLACE FUNCTION example_schema.get_session_variable(var_name character varying, default_value character varying)
  RETURNS character varying AS
$BODY$
if var_name in GD:
    return GD[var_name]
else:
    return default_value
$BODY$
  LANGUAGE 'plpythonu' VOLATILE
  COST 100;
ALTER FUNCTION example_schema.get_session_variable(character varying, character varying) OWNER TO example_schema;
REVOKE EXECUTE ON FUNCTION example_schema.get_session_variable(character varying, character varying) FROM public;
```

Note that by default no-one except the schema owner can access these functions. The schema-owner functions, e.g. get_audit_user(), can use them to get the required data because they use SECURITY DEFINER privileges. This in turn requires setting the search_path for those functions to avoid an untrusted user replacing one of these functions with a dummy, that they could then run with schema owner privileges.

An example of a function that could be used to register application-level details

```sql
CREATE OR REPLACE FUNCTION example_schema.set_context(
    controller_name   example_schema.journal.jn_controller%TYPE,
    action_name       example_schema.journal.jn_action%TYPE,
    ip_address        example_schema.journal.jn_client_ip%TYPE,
    username          example_schema.journal.jn_app_user%TYPE,
    sessionid         example_schema.journal.jn_session%TYPE)
RETURNS void AS
$BODY$
BEGIN
  PERFORM set_session_variable('audit_controller', controller_name);
  PERFORM set_session_variable('audit_action', action_name);
  PERFORM set_session_variable('audit_ip_address', ip_address);
  PERFORM set_session_variable('audit_user', username);
  PERFORM set_session_variable('audit_session', sessionid);
END;
$BODY$
  LANGUAGE 'plpgsql' VOLATILE SECURITY DEFINER
  COST 100;
ALTER FUNCTION example_schema.set_context(character varying, character varying, character varying, character varying, character varying) SET search_path=example_schema, pg_temp;
ALTER FUNCTION example_schema.set_context(character varying, character varying, character varying, character varying, character varying) OWNER TO example_schema;
REVOKE EXECUTE ON FUNCTION example_schema.set_context(character varying, character varying, character varying, character varying, character varying) FROM public;
GRANT EXECUTE ON FUNCTION example_schema.set_context(character varying, character varying, character varying, character varying, character varying) TO app_user;
```

Then a web application connecting as app_user can call
```
SELECT example_schema('example_controller', 'example_action', '10.11.12.134', 'real_name', 'app_session_id');
```

And the correct details will be picked up the the auditing and history functions.

Note that while *dbextend* will use these *plpythonu* functions by default, other approaches to session variables are possible. In the event that a different approach is required *dbextend* suitable functions called *set_session_variable* and *get_session_variable* (together with any specified schema and prefix) can be created and the *dbextend* code will use those instead. Other common approaches include tcl or perl global variables instead of python ones, a temporary table and custom_variable_classes.

For information on various approaches to session variables see:

http://www.depesz.com/index.php/2009/08/20/getting-session-variables-without-touching-postgresql-conf/

http://www.pgsql.cz/index.php/PostgreSQL_SQL_Tricks#Any_other_session_variables

http://www.postgresql.org/docs/8.4/static/runtime-config-custom.html

http://www.postgresql.org/docs/8.4/static/plperl-global.html

http://translate.google.pl/translate?prev=hp&hl=pl&js=y&u=http%3A%2F%2Fwww.truesolutions.pl%2Fblog%2Fbenchmark-procedur-w-postgresql&sl=pl&tl=en&history_state0=

