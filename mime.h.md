[mime.c](../blob/master/mime.c) and [mime.h](../blob/master/mime.h)
are an existing module to support what trn loosely calls “MIME”,
which includes the handling of HTML posts and non-ASCII text posts.

Trn’s HTML parser is a sloppy string replacement engine
similar to what w3m does but generally even sloppier than w3m
(though in some cases it tries harder than w3m).
It makes no attempt to, for example,
render alt text, detect decorative images,
or convert HTML links to plain text.

## Exported typedefs

## Exported constants

## Exported functions

