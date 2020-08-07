## UTF-8–patched Threaded Read News (trn)

This is still a work-in-progress but I’m already using it to read
some mailing lists (UTF-8; some in HTML)
and some fr.* groups (mostly UTF-8, some ISO-8859-15, a little Windows-1252 –
very little if any ISO-8859-1 that I can see).

This version supports *only* UTF-8 output,
but supports posts in UTF-8, ISO-8859-1, ISO-8859-15 and Windows-1252.
The original “character set” conversions (TeX, ISO-8859-1-to-ASCII) assume
most displays are ASCII (or DBCS ¹, for example, or some other character set that isn’t Latin1);
they have been disabled in the process of retrofitting it with UTF-8 support.

In theory,
on a modern system such as Linux
it’s not difficult to make it support other character sets once it supports UTF-8;
unfortunately, trn tries hard to run on ancient systems,
so you can’t really assume iconv exists.
It doesn’t even use curses, just bare termcap/terminfo ²;
it uses [a name I’ve never heard of](../issues/3) to refer to termcap and terminfo;
the code is still written K&R style, with *no enums*.

<figure>
[[/images/Screenshot_2020-08-06_23-15-47.png|Screen shot showing UTF-8 is working in the subject column in the article selector]]
<figcaption>
⯅ <strong>Article selector</strong>
for a local newsgroup gated from number of mailing lists
<p>
</figcaption>
</figure>

<figure>
[[/images/Screenshot_2020-08-06_23-16-22.png|Screen shot showing UTF-8 is working in a text/plain post]]
<figcaption>
⯅ <strong>Plain-text UTF-8 article</strong>
from W3C’s public-html-ig-zh mailing list
<p>
</figcaption>
</figure>

<figure>
[[/images/Screenshot_2020-08-06_23-21-37.png|Screen shot showing UTF-8 is working in the author column in the article selector]]
<figcaption>
⯅ <strong>Article selector</strong>
for fr.lettres.langue.francaise
<p>
</figcaption>
</figure>

<figure>
[[/images/Screenshot_2020-08-06_23-22-09.png|Screen shot showing experimental support for conversion from ISO Latin1–class character sets to UTF-8]]
<figcaption>
⯅ <strong>Plain-text ISO-8859-15 article</strong>
from fr.lettres.langue.francaise
<p>
</figcaption>
</figure>


------

1. The likes of Big5, EUC-JP, Shift_JIS, etc.
2. We could argue that bare termcap/terminfo is more accessible (in the sense that it plays nicer with accessibility software), though.

