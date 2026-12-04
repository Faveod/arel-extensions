# News

## [unreleased]

- `or` no longer drops an `IN` predicate on one column when the other side has an `IN`
  predicate with the same values on another column. `where(name: %w[a b]).or(where(other: %w[a b]))`
  used to generate only `name IN ('a', 'b')`, silently. Rails extracts the predicates that both
  sides share, and two such predicates compared as equal, because their comparison relies on the
  `==` of the attribute, which builds an always truthy node. Same fix as #42, for the node of
  `where(column: [values])` (Rails >= 6.1).
- An attribute from the `arel_table` of a model now gets its type from its type caster. The
  type caster knows that type. Before, `coalesce` and `case` asked the database for it.
- `column_of` now reflects a table on the database that owns that table. Before, it always
  used the connection of `ActiveRecord::Base`. If a model connected to a different database,
  that reflection failed. The failure was silent, thus the function lost its type. On postgres,
  the failed statement also stopped the transaction.
- `column_of` no longer reflects a name that no model declares, if the database has no data
  for that name. `Arel::Table.new` also makes the name of a common table expression. A
  reflection on such a name can only fail. The schema cache keeps the list of data sources,
  thus `column_of` examines that list first.
- MS SQL: `SELECT` over a derived table (e.g. a `UNION` alias) with a `limit`/`offset`
  no longer crashes while generating the SQL. Such a query still needs an explicit
  `order`, since SQL Server requires `ORDER BY` with `OFFSET`/`FETCH`.
- MS SQL: support for `regexp_replace` is added, but note that this requires an
  extension or a paid subscription so don't expect it to work out-of-the-box for
  freely distributed versions of the MS SQL Server.
- `=~` / `!~` no longer blindly rewrite a Ruby `Regexp` into POSIX bracket expressions. 
  It's now translated per database, only where the engine's dialect actually differs from Ruby's,
  so matches behave like Ruby's own regexp engine (MySQL/MariaDB and PostgreSQL, so far),
  including MySQL < 8.0.4 / MariaDB < 10.0.5's older, non-PCRE engine: `\b`/`\B` (word
  boundary) now raise instead of silently matching nothing, since that engine has no such
  concept at all, and character-class shorthands like `[\d]`/`[\w]`, even mixed with other
  content (`[a\d]`) translate correctly instead of matching a literal letter.
  A negated shorthand inside a character class (`[\D]`, `[\S]`, `[\W]`) already works
  natively on PostgreSQL and modern MySQL/MariaDB, but has no representation at all on
  that older engine and now raises there instead of silently matching a literal letter.
  `\H` (Ruby's non-hex-digit shorthand, which none of these engines have a native concept
  of) now raises inside a character class on every database.
  `String` patterns and `regexp_replace` are unaffected.
- SQLite: `=~` / `!~` no longer crash with `no string` when the compared column is `NULL`;
  such rows are now excluded, matching the other databases.
- `find_in_set` for all databases is now supports arrays:
  ```ruby
  (t[:list] & [2,3]).to_sql
  # => (FIND_IN_SET('2', my_table.list) > 0) OR (FIND_IN_SET('3', my_table.list) > 0)
  ```
  It was previously reported in [README.md](README.md) to work, but in reality it never did.

## Release v2.5.0/v1.7.0 (02-09-2026)

- Fix a typo preventing optimizer hints from being applied on SELECT in MySQL.
- Fix a bug (crash) in Group Concat of MSSQL.
- Fix a crash when building a JSON document from numeric literal values (e.g. `Arel.json(col => 1)`), on sqlite and mssql.
- MS SQL: string casts and MD5 input now use `varchar(MAX)`, so long strings are
  no longer truncated at 30 characters (the default when only `varchar` is specified).
- PostgreSQL: JSON creation from non-JSON text now encodes it (`to_jsonb` instead of a
  bare `::jsonb` cast), and `json.set(key, nil)` sets the JSON null member instead of the db's NULL.
- PostgreSQL: an empty JSON array (`Arel.json([])`) is now rendered as `'[]'::jsonb`
  instead of `to_jsonb(array[])`.
- JSON: Booleans (`true`/`false`) are now supported as JSON values, whether as literals
  (`Arel.json({ col => true })`) or boolean columns (`Arel.json({ col => bool_col })`).
- String slicing: the `[range..]` syntax, and calls to `substring` now behave exactly as in Ruby and MySQL, notably handling negative and beginless/endless indices.

## Release v2.4.0/v1.6.0 (23-12-2025)

- Drop supoprt for Ruby < 2.7.
- Drop support for Rails < 5.2.
- Add support for Rails 8 and 8.1.
- Add `byte_size` and `char_length`. They should replace all uses of `length` because it's inconsistent across vendors; it can surprise you and give you byte size when you expect string length.

## Release v2.3.3/v1.5.3 (11-02-2025)

- Fix the `&` operator which does `find_in_set` for mysql and postgres, accepting strings and integers.
- Add `regex_matches`, an alias for `=~`.

## Release v2.3.2/v1.5.2 (02-01-2025)

- Fix a subtle bug on table access as in `table[:col]` in certain situations.
- `==` and `!=` deprecation warnings can stem from `arel` itself, so now we don't emit them because they're plain wrong.

## Release v2.3.1/v1.5.1 (20-12-2024)

- Fallback to Ruby's Warning module if ActiveSupport doesn't exist. Relevant for old Rails versions.
- Added documentation on how to _"properly"_ configure the deprecator in a Rails application.

## Release v2.3.0/v1.5.0 (19-12-2024)

- Use ActiveSupport's deprecation machinery instead of Ruby's Warning module.
- Fix a bug with group concat that didn't correctly check for the separator value.

## Release v2.2.2/v1.4.2 (27-11-2024)

- Fix deprecation warnings for `==` and `!=`, showing the true location.
- Always emit deprecation warnings for `==` and `!=`.

## Release v2.2.1/v1.4.1 (08-11-2024)

- Improved deprecation warnings for `==` and `!=`, showing the location where they're called.

## Release v2.2.0/v1.4.0

- MS SQL: restrict date-quoting to Arel <= 6 (Rails 4.2)
- MS SQL: turn on warnings on requires only when gem is found
- Rails: 7.2 support for mysql, postgres, and sqlite.
- Attributes: deprecate `==` and `!=`. They're causing issues with
  `active_record`, and they're not sanitary.

## Release v2.1.11/v1.3.11

- MS SQL: turn on warnings on requires only when necessary.

## Release v2.1.10/v1.3.10

- MS SQL: add support for jruby 9.4 via [activerecord-jdbc-alt-adapter](https://rubygems.org/gems/activerecord-jdbc-alt-adapter/)

## Release v2.1.9/v1.3.9

### Bug Fixes

- Postgres:
  - Datetime formatting in postgres now behaves like mysql: if the target
    timezone is a string, we automatically consider that you're trying to
    convert from `UTC`.
  - Datetime casting will now automatically ask for a
    `timestamp without timezone`, also aligning with the expected befavior
    in mysql. This also makes casting work better with timezone conversion,
    especially if you don't pass the timezone from which you're converting
    to.
    ```ruby
    scope
      .select(Arel.quoted('2022-02-01 10:42:00')
      .cast(:datetime)
      .format_date('%Y/%m/%d %H:%M:%S', 'Europe/Paris')
      .as('res'))
    ```
    Will produce:
    ```sql
    SELECT TO_CHAR(
        CAST('2022-02-01 10:42:00' AS timestamp without time zone) AT TIME ZONE 'UTC' AT TIME ZONE 'Europe/Paris',
        'YYYY/MM/DD HH24:MI:SS'
      )
      AS "res"
    -- …
    ```

## Release v2.1.7/v1.3.7

### New Features

- `o.format_date` as an alternative to `o.format`
  The actual behavior of `format` is inconsistent across DB vendors: in mysql we
  can format dates and numbers with it, and in the other ones we only format
  dates.

  We're planning on normalizing this behavior. We want `format` to "cleverly"
  format dates or numbers, and `format_date` / `format_number` to strictly
  format dates / numbers.

  The introduction of `format_date` is the first step in this direction.

## Release v2.1.6/v1.3.6

### Bug Fixes

- This used to fail.
  ```
  Arel.when(a).then(b).format('%Y-%m-%d')
  ```

### New Features

- `o.present`, a synonym for `o.not_blank`
- `o.coalesce_blank(a, b, c)`
- `o.if_present`, if the value is `null` or blank, then it returns `null`,
  otherwise, it returns the value.  Inspired by rails' `presence`.
