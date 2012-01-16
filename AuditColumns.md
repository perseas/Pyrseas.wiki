[Enhancer](Enhancer) will be able to generate various types of audit columns that are maintained automatically and cannot be altered by the session user.

- Created By User
- Created Timestamp
- Created By IP Address
- Modified By User
- Modified Timestamp
- Modified By IP Address

The *Created* columns will be set automatically on INSERT, and will be set to the OLD value on an update so they cannot be altered by the session user.

The *Modified* columns will be set automatically on INSERT and UPDATE so they cannot be set by the session user.

The *User* columns will use a function to get the name of the user to insert. By default this function will return *SESSION_USER*, but the developer can override this function (or use a different function) as required; for example to return the user's application login for a web application that uses the a single database user to connect to the database.

The *IP Address* columns will use a function to get the IP Address to insert. By default this function will return *inet_client_addr()*, but the developer can override this function (or use a different function) as required; for example to return the end users' IP address as reported by the web server for a web application behind a reverse proxy.

The input yaml file will optionally contain one or more *audit* config sections specifying what audit columns are required and what their names are. 

A table can be marked as audited in the yaml file: if the yaml file contains no *audit* configuration then a default configuration will be generated; if the yaml file contains a single *audit* configuration then that configuration will be used; if the yaml file contains multiple configurations then the configuration to be used must be specified, or an exception is raised.

The default configuration for an audited table is to set the user and timestamp audit columns, but not the IP address ones (because they are generally less useful):

Therefore the simplest example:

    schema example_schema:
      table audit_examples:
        audited: true
        columns:
        - audit_code:
            not_null: true
            type: character varying(5)
        - audit_name:
            not_null: true
            type: character varying(40)

> [jmafc] As mentioned in [Enhancer](Enhancer), I'd get rid of the columns as these would come either from the database or input db spec.

Will generate a database table with 4 extra columns, where those columns are maintained automatically and cannot be set by the session user:

- created_by_user
- created_timestamp
- modified_by_user
- modified_timestamp

A more complicated example with an *audit* configuration specifying the columns required:

    config:
      audit:
      - default:
          columns:
          - created_by:
              not_null: true
              type: character varying(63)
              auto: created_by_user
          - created_date_time:
              not_null: true
              type: timestamp with time zone
              auto: created_timestamp
          - created_by_ip:
              not_null: true
              type: inet
              auto: created_by_ip_address
          - modified_by:
              not_null: true
              type: character varying(63)
              auto: modified_by_user
          - modified_date_time:
              not_null: true
              type: timestamp with time zone
              auto: modified_timestamp
          - modified_by_ip_address:
              not_null: true
              type: inet
              auto: modified_by_ip_address
    schema example_schema:
      table audit_examples:
        audited: true
        columns:
        - audit_code:
            not_null: true
            type: character varying(5)
        - audit_name:
            not_null: true
            type: character varying(40)
        primary_key:
          audit_examples_pkey:
            access_method: btree
            columns:
            - audit_code

> [jmafc] I'd prefer to use the Pyrseas "official" name as the element name in the columns list, and have the locally adopted name as an attribute, e.g.,

```yaml
          columns:
          - created_by_user:
              name: created_by
              not_null: true
              type: character varying(63)
          - created_timestamp:
              name: created_date_time
              not_null: true
              type: timestamp with time zone
```

A final example with a multiple *audit* configurations:

    config:
      audit:
      - last_modified_only:
          columns:
          - modified_date_time:
              not_null: true
              type: timestamp with time zone
              auto: modified_timestamp
      - full:
          columns:
          - created_by:
              not_null: true
              type: character varying(63)
              auto: created_by_user
          - created_date_time:
              not_null: true
              type: timestamp with time zone
              auto: created_timestamp
          - created_by_ip:
              not_null: true
              type: character varying(15)
              auto: created_by_ip_address
          - modified_by:
              not_null: true
              type: character varying(63)
              auto: modified_by_user
          - modified_date_time:
              not_null: true
              type: timestamp with time zone
              auto: modified_timestamp
          - modified_by_ip_address:
              not_null: true
              type: character varying(15)
              auto: modified_by_ip_address
    schema example_schema:
      table audit_examples:
        audited: full
        columns:
        - audit_code:
            not_null: true
            type: character varying(5)
        - audit_name:
            not_null: true
            type: character varying(40)
        primary_key:
          audit_examples_pkey:
            access_method: btree
            columns:
            - audit_code
      table simple_audits:
        audited: last_modified_only
        columns:
        - simple_code:
            not_null: true
            type: character varying(5)
        - simple_name:
            not_null: true
            type: character varying(40)
        primary_key:
          audit_examples_pkey:
            access_method: btree
            columns:
            - simple_code

Note [Enhancer](Enhancer) will attempt to cast the calculated value for the column to the datatype specified, e.g. *inet* to *character varying(15)*. Note that this will fail for an IPv6 address, which is not [Enhancer](Enhancer)'s fault or problem!

Here is the database code that would be generated by the last example above. Note the actual output from [Enhancer](Enhancer) is the yaml code required for *yamltodb* to generate this DDL, rather than the DDL itself. Also note that this assumes that the config section is not specifying an owner for the code, or and prefix/suffix text for the trigger and function names:

```SQL
CREATE OR REPLACE FUNCTION example_schema.get_audit_user()
  RETURNS character varying AS
$BODY$
BEGIN
  RETURN CURRENT_USER;
END;
$BODY$
  LANGUAGE 'plpgsql';

CREATE OR REPLACE FUNCTION example_schema.get_audit_ip_address()
  RETURNS inet AS
$BODY$
BEGIN
  RETURN inet_client_addr();
END;
$BODY$
  LANGUAGE 'plpgsql';

CREATE OR REPLACE FUNCTION example_schema.audit_full()
  RETURNS trigger AS
$BODY$
BEGIN
  IF TG_OP = 'INSERT' THEN
    NEW.created_timestamp := CURRENT_TIMESTAMP::timestamp(0);
    NEW.created_by_user := get_audit_user();
    NEW.created_by_ip_address := get_audit_ip_address();
  ELSIF TG_OP = 'UPDATE' THEN
    NEW.created_timestamp := OLD.created_timestamp;
    NEW.created_by_user := OLD.created_by_user;
    NEW.created_by_ip_address := OLD.created_by_ip_address;
  END IF;
  NEW.modified_timestamp := CURRENT_TIMESTAMP::timestamp(0);
  NEW.modified_by_user := get_audit_user(); 
  NEW.modified_by_ip_address := get_audit_ip_address(); 
 
  RETURN NEW;
END;
$BODY$
  LANGUAGE 'plpgsql';

CREATE OR REPLACE FUNCTION example_schema.audit_last_modified_only()
  RETURNS trigger AS
$BODY$
BEGIN
  NEW.modified_timestamp := CURRENT_TIMESTAMP::timestamp(0);
 
  RETURN NEW;
END;
$BODY$
  LANGUAGE 'plpgsql';

CREATE TRIGGER audit_examples_20_audit_full
  BEFORE INSERT OR UPDATE
  ON example_schema.audit_examples
  FOR EACH ROW
  EXECUTE PROCEDURE example_schema.audit_full();

CREATE TRIGGER simple_audits_20_audit_last_modified_only
  BEFORE INSERT OR UPDATE
  ON example_schema.simple_audits
  FOR EACH ROW
  EXECUTE PROCEDURE example_schema.audit_last_modified_only();
```