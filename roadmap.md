What Next
---------

Unsettled list of ideas on how to move forward, very roughly in potential implementation order.

- Complete TODOs, namely:

  - constraint.py: diff_map's for CHECK, PRIMARY KEY, FOREIGN_KEY and UNIQUE constraints
  - index.py: diff_map code for changes to indexed columns
  - table.py: ClassDict.link_refs/diff_map: there can be more than one FOREIGN KEY for a given PRIMARY
  - table.py: Table.diff_map: deal with columns out of order?

- Add support for TYPEs (ENUM) /DOMAINs (Pagila sample db)

- Add support for inherited tables (autodoc regression db)

- Add support for other objects:  views, functions, etc.

- Work on initial release of appgen (CRUD data maintenance)