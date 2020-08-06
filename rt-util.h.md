[rt-util.c](../blob/master/rt-util.c) and [rt-util.h](../blob/master/rt-util.h)
are an existing module serving an unknown function.

## Exported types

## Exported constants

## Global variables


## Exported functions and macros

### compress_from
- char* compress_from(char* from, int size)
- from: An RFC-822 style name–address
- size: Desired maximum width in character cell units

Calls either compress_name() or compress_address()
depending on whether the name–address field has a name or is a bare address.

_compress_from_ uses a static buffer of size _LBUFLEN characters.

### compress_name
- char* compress_name(char* name, int max)
- from: A name
- max: Desired maximum width in character cell units

If the specified _from_ name is too wide,
use some acrobatics to trim it down so that it fits in _max_ character cells.
Pad the result to exactly _max_ character cells wide.
