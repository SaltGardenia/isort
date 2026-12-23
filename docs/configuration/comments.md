# Comments

isort preserves comments and keeps them associated with the imports they
describe.  Because imports may be reordered or reflowed, a comment can move
together with its import, or to the first line of a reflowed statement.

A comment on the line immediately before an import moves with that import:

```python
import alpha
# Used by the public API.
import zebra
import beta
```

is sorted as:

```python
import alpha
import beta
# Used by the public API.
import zebra
```

A comment at the start of the file, before any imports, is treated as a file
header and stays at the top:

```python
# Copyright header
import zebra
import alpha
```

becomes:

```python
# Copyright header
import alpha
import zebra
```

When an import is reflowed over multiple lines, comments inside the
parentheses are moved to the first line of the statement.  For example, with
`multi_line_output = 3` and a `line_length` that requires wrapping:

```python
from third_party import (
    lib_one,
    # Only available on Windows.
    lib_two,
    lib_three,
)
```

becomes:

```python
from third_party import (  # Only available on Windows.
    lib_one,
    lib_three,
    lib_two
)
```

Trailing comments on import items are handled in the same way.  If several
items have trailing comments, the comments are joined with `; `:

```python
from x import (
    a_long_name,  # trailing A
    b_long_name,  # trailing B
)
```

becomes:

```python
from x import (  # trailing A; trailing B
    a_long_name,
    b_long_name
)
```

The same rules apply when isort combines several import statements from the
same module.  To keep isort from changing a section of a file, use an action
comment; see [Action comments](action_comments.md).
