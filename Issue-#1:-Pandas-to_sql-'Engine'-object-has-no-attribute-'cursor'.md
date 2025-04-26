# Issue - Pandas to_sql 'Engine' object has no attribute 'cursor'

## The issue

The issue `Pandas to_sql 'Engine' object has no attribute 'cursor'` can be found in https://github.com/pandas-dev/pandas/issues/60684.

When using `pandas.to_sql()` with a SQLAlchemy engine, a runtime error occurs: 'Engine' object has no attribute cursor, since it assumes that the `con` parameter is a DBAPI connection, with a .cursor() method. While passing an Engine, we must first get a proper connection, as it does not have that attribute.

## Requirements

Developers use `DataFrama.to_sql()` to upload large DataFrames to a database. It is expected that raw DBAPI connections or SQLAlchemy connections are accepted.

* As a developer, I want `df.to_sql()` to work when passing a SQLAlchemy Engine by automatically connecting it, so I don't have to manually call `.connect()` every time.

## Source code files

The following files are involved in the issue:
* `pandas/io/sql.py` - Contains `to_sql()` and database handling code
* `pandas/io/sql/_sql.py` - Backend of the SQL I/O subsystem
* `pandas/tests/io/sql/test_sql.py` - Contains tests for `to_sql()`

```
def to_sql(
    self,
    name: str,
    con,
    schema: str | None = None,
    if_exists: str = "fail",
    index: bool = True,
    index_label=None,
    chunksize=None,
    dtype=None,
    method=None,
) -> None:
```

## Design of the fix

Because this issue stems from the common confusion between SQLAlchemy Engine and raw database connections, there is a growing consensus that `pandas.to_sql()` should be more flexible and user-friendly in handling these types. After researching the problem and typical usage patterns, we designed a solution that covers the following situations:

* When a user passes a SQLAlchemy Engine instead of a direct DBAPI connection, Pandas should automatically create a connection by calling `engine.connect()` internally, without raising an error;

* When a user passes a valid DBAPI connection, with a .cursor() method, Pandas should proceed without modification, maintaining backward compatibility.

In order to make the fix work as naturally as possible, we planned to minimize user impact, having the function intelligently detect the type of the con parameter without requiring the user to change their code.

## Fix source code

aaaaaaaa

## Submit the fix

aaaaaaaa
