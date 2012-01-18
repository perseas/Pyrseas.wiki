[Enhancer](Enhancer) will be able to generate various denormalizations that are maintained automatically and cannot be altered by the session user.

The denormalizations fall into three categories:

- Column values copied from a parent table to a child table via a specified foreign key
- Column values aggregated from a child table to a parent table via a specific foreign key and aggregate
- Column values calculated from other columns in the table

> [jmafc] For the last item, I'd prefer to use C.J. Date's terminology, In Tutorial D syntax, the computed value is specified with EXTEND. The BNF is:

    <extend> ::= EXTEND <relation_exp> ADD ( <extend add commalist> )
    <extend add> ::- <exp> AS <attribute_name>

An example given by Date is:

    EXTEND P ADD ( WEIGHT * 454 ) AS GMWT

In terms of the YAML file, this could be specified as

```yaml
table t1:
  extend columns:
  - gmwt:
    expression: weight * 454
```

Tutorial D also has a SUMMARIZE operator which would be suitable for the aggregates.

> [rhunwicks] 

> I'd be inclined to :

```yaml
table t1:
  columns:
  - gmwt:
    extend_expression: __weight__ * 454
```

> The advantage of keeping the *columns* schema structure rather than creating a new *extend columns* is that round-tripping will work better. I.e. I think some users will want to make changes to the database, run *dbtoyaml* and still end up with a file that they can use. It will be harder for them to keep track of what has changed if a column moves from *extend columns* to *columns*.

> I also think we might want some way of referring to columns, hence the __ delimiters. I'm not as knowledgeable about Codd and Date and relational theory as I'd like, but I know from experience that the value you want to store might not be derived from the other attributes in the tuple. For example:

```yaml
table t1:
  columns:
  - change_at_last_measurement:
    extend_expression: NEW.item_value - OLD.item_value
```

> If we push the text from *extend_expression* straight into the trigger function, then we require the user to create expressions using the NEW and OLD record variables. If we want to work at a higher level we either need to search the string for tokens matching column names but not preceded by (case-insensitive) NEW or OLD - which I think is probably tricky - or we need some way of identifying columns so what we can replace *__item_value__* with *NEW.item_value* in the normal case.

> The Oracle systems I have built with this functionality had other internal variables in the trigger code that we sometimes needed to reference too. Mostly this was to do with creating tables of records to allow business rules to be enforced at the end of the transaction, but until I get working trigger for the two-way denormalization running I don't know if we'll need something similar in Postgresql

> [rhunwicks] Should we allow aggregates created with CREATE AGGREGATE, or should we limit it to SQL standard ones?

A simple example of a copy denormalization, where the value of *parent_other_column* is copied from *parent_table.other_column* into *child_table* using the *child_parent_fk* foreign key:

```yaml
schema example_schema:
  table denorm_examples:
    columns:
    - child_id:
        default: nextval('example_schema.example_seq'::regclass)
        not_null: true
        type: integer
    - parent_id:
        not_null: true
        type: integer
    - parent_other_column:
        not_null: true
        type: character varying(20)
        copied_from:
            foreign_key: child_parent_fk
            column: other_column
    foreign_keys:
      child_parent_fk:
        columns:
        - parent_id
        on_delete: restrict
        on_update: restrict
        references:
          columns:
          - parent_id
          schema: example_schema
          table: parent_table
    indexes:
      child_parent_fk_i:
        access_method: btree
        columns:
        - parent_id
    primary_key:
      denorm_examples_pkey:
        access_method: btree
        columns:
        - child_id
```

> [rhunwicks] Start

> This example is one where I am much more comfortable with a single yaml definition covering both schema and business logic. I can't instinctively see where you can split it out without making the enhance.yaml completely dependent on the schema.yaml - the denormalization has to specify the foreign key to use, and if it specified in a separate file I think we will make it harder for the user, who will eventually put the spell the foreign key incorrectly and have to debug it, or worse specify the wrong foreign key entirely and not realize it - not very likely but not unheard of where there are two foreign keys to the same parent table.

> That said, I created a separate yaml example here in case you want to include it or use it to replace the example above.

This example can also be done using separate schema and enhancement definition files:

schema.yaml

```yaml
schema example_schema:
  table denorm_examples:
    columns:
    - child_id:
        default: nextval('example_schema.example_seq'::regclass)
        not_null: true
        type: integer
    - parent_id:
        not_null: true
        type: integer
    - parent_other_column:
        not_null: true
        type: character varying(20)
    foreign_keys:
      child_parent_fk:
        columns:
        - parent_id
        on_delete: restrict
        on_update: restrict
        references:
          columns:
          - parent_id
          schema: example_schema
          table: parent_table
    indexes:
      child_parent_fk_i:
        access_method: btree
        columns:
        - parent_id
    primary_key:
      denorm_examples_pkey:
        access_method: btree
        columns:
        - child_id
```

enhance.yaml

```yaml
schema example_schema:
  table denorm_examples:
    columns:
    - parent_other_column:
        copied_from:
            foreign_key: child_parent_fk
            column: other_column
```

> We could also exclude *parent_other_column* from schema.yaml completely and just define it in enhance.yaml, but I think that in many cases (i.e. mine :-) ) the column will already exist in the schema definition because it is currently being maintained by a hand-coded trigger or application code. I also think that this will make it harder for the user to understand what is going on - i.e. if they know the column is supposed to be in the database they will expect to see it in the schema.yaml file.

> Alternatively we could define the denormalization on the parent table by specifying what tables to copy it to and which column in those tables should receive the denormalized value, but I think this will be more confusing and error prone - if I add a new table and want it to include a denormalized value it is easier for me to define it while I am defining the new table, and know what the foreign is called, etc. rather than have to navigate to a completely different part of a potentially very large file to add the definition to the column in the parent table
 
> [rhunwicks] End

Note that the denormalized column can only be `not_null: true` if all the columns that make up the foreign key are `not_null: true`, and the column in the parent table is also `not_null: true`

A simple example of an aggregate denormalization, where the value of *parent_aggregate* is summmed from *child_table.other_column* into *parent_table* using the *child_parent_fk* foreign key:

```yaml
schema example_schema:
  table denorm_parents:
    columns:
    - parent_id:
        default: nextval('example_schema.example_seq'::regclass)
        not_null: true
        type: integer
    - parent_aggregate:
        type: integer
        aggregated_from:
            schema: example_schema
            table: child_table
            foreign_key: child_parent_fk
            column: other_column
            aggregate: sum
    primary_key:
      denorm_examples_pkey:
        access_method: btree
        columns:
        - parent_id
```

> [rhunwicks] Start

This example can also be done using separate schema and enhancement definition files:

schema.yaml

```yaml
schema example_schema:
  table denorm_parents:
    columns:
    - parent_id:
        default: nextval('example_schema.example_seq'::regclass)
        not_null: true
        type: integer
    - parent_aggregate:
        type: integer
    primary_key:
      denorm_examples_pkey:
        access_method: btree
        columns:
        - parent_id
```

enhance.yaml

```yaml
schema example_schema:
  table denorm_parents:
    columns:
    - parent_aggregate:
        type: integer
        aggregated_from:
            schema: example_schema
            table: child_table
            foreign_key: child_parent_fk
            column: other_column
            aggregate: sum
```

> As before you could exclude the *parent_aggregate* column from schema.yaml and define the type in the enhance.yaml, but I think it should be defined in the schema.yaml for the same reasons I gave for the *copied_from* example.

> Similarly, you could define the aggregate on the column in the child table by specifying which column in which parent table should receive the aggregate, but I think that it is more intuitive to define it on the table that is receiving the value. After all, if I want to know where a column value is coming I will start by looking at the definition for that table, rather than searching the whole file for that column name to find the place where it is defined against a child table

> We need to decide what to do when the parent table has no child records - the logical SQL thing would be to say that the aggregate value is NULL, which in turn means that the column in the parent table cannot be `not_null: true`. However, in business terms, the denormalization is often for things like *total_order_value* or *number_of_line_items* where the logical answer is 0. Note that this only holds true for sum and count, for min and max having 0 as a default/empty value makes less sense.

> [rhunwicks] End

A simple example of an calculated denormalization, where the value of *total_value* is calculated from *item_price* and *qty*:

```yaml
schema example_schema:
  table order_items:
    columns:
    - order_id:
        not_null: true
        type: integer
    - item_no:
        not_null: true
        type: integer
    - item_price:
        not_null: true
        type: numeric(10,2)
    - qty:
        not_null: true
        type: integer
    - total_value:
        type: numeric(10,2)
        calculated_from: {item_price} * {qty}
    primary_key:
      order_items_pkey:
        access_method: btree
        columns:
        - order_id
        - item_no
```

> [rhunwicks] Start

This example can also be done using separate schema and enhancement definition files:

schema.yaml

```yaml
schema example_schema:
  table order_items:
    columns:
    - order_id:
        not_null: true
        type: integer
    - item_no:
        not_null: true
        type: integer
    - item_price:
        not_null: true
        type: numeric(10,2)
    - qty:
        not_null: true
        type: integer
    - total_value:
        type: numeric(10,2)
    primary_key:
      order_items_pkey:
        access_method: btree
        columns:
        - order_id
        - item_no
```

enhance.yaml

```yaml
schema example_schema:
  table order_items:
    columns:
    - total_value:
        calculated_from: {item_price} * {qty}
```

> As before you could exclude the *total_value* column from schema.yaml and define the type in the enhance.yaml, but I think it should be defined in the schema.yaml for the same reasons I gave for the *copied_from* example.

> We need to decide how you declare the calculation such that dbenhance can get the sql correct. Two obvious answers either a delimiter that indicates which tokens in the calculation are column names (as above), or a straight piece of SQL, e.g. `NEW.item_price * NEW.qty`

> [rhunwicks] End

> [rhunwicks] Start

> I need to add the intermediate yaml and the SQL for these examples.

> The *copied_from* and *aggregated_from* denormalizations are a little bit complicated because you need triggers that fire on both tables:

>* Obviously, when a row in the child table with a *copied_from* denormalization is inserted or updated we need to copy the value from the parent row
>* Also, if I change the value of a column in a parent table that is copied to one or more child tables I need to update all the rows in the child table that have a foreign key to the parent row
>* Obviously, when a row in the parent table with an *aggregate_from* denormalization is inserted or updated we need to either recalculate the aggregate, or trust that the old value was correct and use it to replace any change made by the query
>* Also, if I change the value of a column in a child table that is aggregated into a parent table I need to recalculate the aggregate and update the parent row
>* Also, if I change the value of a column in a child table that is part of the foreign key used to create an aggregate in  a parent table I need to recalculate the aggregate and update the parent row

> Finally, I haven't tried this yet in postgresql, but in Oracle you would be setting youself up for the dreaded mutating table error if there are denormalizations going both ways at the same time.

> [rhunwicks] End
