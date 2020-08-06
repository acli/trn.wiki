[rt-util.c](../blob/master/rt-util.c) and [rt-util.h](../blob/master/rt-util.h)
are an existing module serving an unknown function.

## Exported types

## Exported constants

## Global variables


## Exported functions and macros

### compress_from
- char* compress_from(char* from, int size)
- from: A name
- size: Desired maximum width in character cell units

If the specified _from_ name is too wide,
use some acrobatics to trim it down so that it fits in _size_ character cells.
Pad the result to exactly _size_ character cells wide.

_compress_from_ uses a static buffer of size _LBUFLEN characters.