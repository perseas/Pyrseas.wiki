This is a placeholder for discussing a new Pyrseas tool (see issue #17).

The Pyrseas programs *yamltodb* and *dbtoyaml* are general purpose tools, in the vein of pg_dump and pg_restore: i.e. they have no interest in the objects in the database, they just process them as-is and they do not add or remove any code from the database.

There is a case for extending Pyrseas based on the following hypothesis:

* It is better to enforce data integrity as close to the database as possible
* It is better to use native Postgresql functionality where possible, e.g. domains, enums, foreign key and check constraints
* Some common data integrity and business logic requirements cannot be enforced in the database without code, e.g. denormalisations, rollups, audit timestamps and journal/history tables
* These things are frequently not implemented in the database because it is not considered cost-effective
* If these things could be implemented declaratively then it would be cost-effective to implement them in the database, and the data would be better protected as a result, and both the developer and the DBA would sleep better at night.

Enhancer (*dbenhance*) will be an add-on tool to Pyrseas. It will use a yaml input file very similar to the input file for *yamltodb*, but with additional syntax describing the business logic to be generated into the database.
The output from Enhancer will be another yaml file in the format required for input to *yamltodb*. This allows Enhancer users to maintain a single yaml file (usually under version-control) defining both the database objects and some additional business logic, but does not affect current users of Pyrseas and does not duplicate any of the existing functionality of Pyrseas.

> [jmafc] I envisioned something somewhat different, namely:

Dbenhance will accept two or three arguments.  The first is a current database spec.  This could be either in the form of a database name, or the output of a *dbtoyaml* (I haven't decided whether one is preferable to the other or whether we should support both).  The second argument would be a hand-coded YAML file containing the desired enhancements.  The third input would be an optional configuration file.  Proposed syntax:

`dbenhance (dbname | dbname.yaml) enhance.yaml --config config.file`

Dbenhance would output SQL statements, like *yamltodb* does.  Simple use case:  start off with a database with a film table as [here](http://pyrseas.wordpress.com/2011/08/23/audit-trails/). Assume for simplicity sake that "audit_trails: true" means only adding the "last_update" column as in the post.  Then the enhance.yaml file would just consist of:

```yaml
schema public:
  table film:
     audit_trails: true
```

Then dbenhance would output something like this:

```sql
ALTER TABLE film ADD COLUMN last_update timestamp with time zone NOT NULL DEFAULT now();
CREATE OR REPLACE FUNCTION last_updated() ...;
CREATE TRIGGER last_updated ...;
```

Although the configuration could be an intro part of enhance.yaml, I think you'd want to use it multiple times, across databases or projects. I'm also undecided as to whether YAML is the best format for the config file.

Ideally, dbenhance should be idempotent, i.e., if it's re-run against the example database above, it should not regenerate the statements since it will see the table is already "audited." OTOH, if the config file now says that in addition to a timestamp, we also need a username, then it would generate the statements to add just that.

> [jmafc] End

Enhancer will support round-tripping: either by processing a *dbtoyaml* output file and converting the generated business logic back to the declarations; or by allowing a *dbtoyaml* output file to be used as its own input file, and only generating new or changed business logic. Previously generated business logic which has not been changed would be passed through to *yamltodb* unchanged.

Potential Functionality to be implemented by Enhancer includes:

- Denormalizations
- [Audit Columns](AuditColumns)
- History tables
- Summary tables