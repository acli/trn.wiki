## UTF-8–patched Threaded Read News (trn)

This is still a work-in-progress but I’m already using it to read
some mailing lists (UTF-8, some in HTML)
and some fr.* groups (mostly UTF-8, some ISO-8859-15, a little Windows-1252).

This patched version supports *only* UTF-8 output.
Input in UTF-8, ISO-8859-1, ISO-8859-15 and Windows-1252 are supported.
The original “character set” conversions (TeX, ISO-8859-1-to-ASCII) assume
most displays are ASCII (or DBCS, for example, or some other character set that isn’t Latin1);
they have been disabled in the process of retrofitting it with UTF-8 support.

In theory,
on a modern system such as Linux
it’s not difficult to make it support other character sets once it’s made to support UTF-8,
but unfortunately trn seems to have been written to make sure it still runs on ancient systems:
trn is not even using curses, just bare termcap/terminfo¹;
it uses [a name no one understands](../issues/3) to refer to termcap and terminfo;
the code is still written in K&R C, with *no enums*.

<figure>
[[/images/Screenshot_2020-08-04_02-59-21.png|Screen shot showing UTF-8 is working in the article selector]]
<figcaption>
⯅ <strong>Article selector</strong>
from a local newsgroup gated from number of mailing lists
<p>
</figcaption>
</figure>

<figure>
[[/images/Screenshot_2020-08-04_03-00-49.png|Screen shot showing UTF-8 is working in a text/plain post]]
<figcaption>
⯅ <strong>Plain-text UTF-8 article</strong>
from W3C’s public-html-ig-zh mailing list
<p>
</figcaption>
</figure>

<figure>
[[/images/Screenshot_2020-08-04_17-47-31.png|Screen shot showing experimental support for conversion from ISO Latin1–class character sets to UTF-8]]
<figcaption>
⯅ <strong>Plain-text ISO-8859-15 article</strong>
from fr.lettres.langue.francaise
<p>
</figcaption>
</figure>

------

1. We could argue that bare termcap/terminfo is more accessible (in the sense that it plays nicer with accessibility software), though.

