[Enhancer](Enhancer) will be able to generate various types of audit columns that are maintained automatically and cannot be altered by the session user.

- Created By User
- Created Timestamp
- Created By IP Address
- Modified By User
- Modified Timestamp
- Modified By IP Address

The *Created* columns will be set automatically on INSERT, and will be set to the OLD value on an update so they cannot be altered by the session user.

The *Modified * columns will be set automatically on INSERT and UPDATE so they cannot be set by the session user.

The *User* columns will use a function to get the name of the user to insert. By default this function will return *SESSION_USER*, but the developer can override this function (or use a different function) as required; for example to return the user's application login for a web application that uses the a single database user to connect to the database.

The *IP Address* columns will use a function to get the IP Address to insert. By default this function will return *inet_client_addr()*, but the developer can override this function (or use a different function) as required; for example to return the end users' IP address as reported by the web server for a web application behind a reverse proxy.

If the column name exactly matches the default name, then [Enhancer](Enhancer) will generate the required code if the column definition contains `auto: true`

An example of a table containing all the audit columns and using the simplest possible definitions (i.e. the defaults)

      table audit_examples:
        columns:
        - audit_code:
            not_null: true
            type: character varying(5)
        - audit_name:
            not_null: true
            type: character varying(40)
        - created_by_user:
            not_null: true
            type: character varying(63)
            auto: true
        - created_timestamp:
            not_null: true
            type: timestamp without time zone
            auto: true
        - created_by_ip_address:
            not_null: true
            type: inet
            auto: true
        - modified_by_user:
            not_null: true
            type: character varying(63)
            auto: true
        - modified_timestamp:
            not_null: true
            type: timestamp without time zone
            auto: true
        - modified_by_ip_address:
            not_null: true
            type: inet
            auto: true
        primary_key:
          audit_examples_pkey:
            access_method: btree
            columns:
            - audit_code

An slightly more complicated example where the column names do not match the [Enhancer](Enhancer) defaults and the correct automation has to be specified by name

      table audit_examples:
        columns:
        - audit_code:
            not_null: true
            type: character varying(5)
        - audit_name:
            not_null: true
            type: character varying(40)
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
        primary_key:
          audit_examples_pkey:
            access_method: btree
            columns:
            - audit_code

[Enhancer](Enhancer) will attempt to cast the calculated value for the column to the datatype specified, e.g. *inet* to *character varying(15)*. Note that this will fail for an IPv6 address, which is not [Enhancer](Enhancer)'s fault or problem!

