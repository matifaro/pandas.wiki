# Issue - no warning with invalid pd.set_option('display.max_colwidth')

## The issue

aaaaaaaa

## Requirements

aaaaaaaa

## Design of the fix

aaaaaaaa

## Source code files

The source files modified on this issue were:

- Creating the exception:
   - errors/__init__.py - create class InvalidValueArgument
- Changing the function
   - io/formats/format.py - changing function _make_fixed_width to raise exception
- Testing
   - tests/io/formats/test_format.py - adding test to new conditions
   - tests/io/formats/test_errors.py - adding test to new exception

## Fix source code

We start by creating the new exception that will catch the situation we want to mitigate.

```
class InvalidValueArgument(ValueError):
    """
    Exception raised by an argument with the right type but an invalid value.
    Please read the documentation to better understanding of the range of the argument.
    """
```

Now we can adapt the function to catch the exception.

```
def _make_fixed_width(
    strings: list[str],
    justify: str = "right",
    minimum: int | None = None,
    adj: printing._TextAdjustment | None = None,
) -> list[str]:
    if len(strings) == 0 or justify == "all":
        return strings

    if adj is None:
        adjustment = printing.get_adjustment()
    else:
        adjustment = adj

    max_len = max(adjustment.len(x) for x in strings)

    if minimum is not None:
        max_len = max(minimum, max_len)

    conf_max = get_option("display.max_colwidth")
    if conf_max < 4:
        raise InvalidValueArgument
    if conf_max is not None and max_len > conf_max:
        max_len = conf_max

    def just(x: str) -> str:
        if conf_max is not None:
            if (conf_max > 3) & (adjustment.len(x) > max_len):
                x = x[: max_len - 3] + "..."
        return x

    strings = [just(x) for x in strings]
    result = adjustment.justify(strings, max_len, mode=justify)
    return result
```

## Submit the fix

aaaaaaaa
