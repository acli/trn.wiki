## UTF-8–patched Threaded Read News (trn)

This is still a work-in-progress but I’m already using it to read
some mailing lists (UTF-8; some in HTML)
and some fr.* groups (mostly UTF-8, some ISO-8859-15, a little Windows-1252 –
very little if any ISO-8859-1 that I can see).

This version supports *only* UTF-8 output,
but supports posts in UTF-8, ISO-8859-1, ISO-8859-15 and Windows-1252.¹
The original “character set” conversions (TeX, ISO-8859-1-to-ASCII) assume
most displays are ASCII (or DBCS ², for example, or some other character set that isn’t Latin1);
they have been disabled in the process of retrofitting it with UTF-8 support.

In theory,
on a modern system such as Linux
it’s not difficult to make it support other character sets once it supports UTF-8;
but trn should probably be made to work on a system with no iconv.
For context,
it doesn’t even use curses, but bare termcap/terminfo ³
(and calls it by [a name I’ve never heard of](../issues/3));
the code is still written K&R style;
it does not even believe in enums.

*Note:*
I did this because I found reading mailing lists way too painful.
I set up INN and tried three different newsreaders just to figure out
a way to read all those mailing lists in a less painful way.
When I got trn up I didn’t even know AIOE exists,
and I found trn didn’t quite work because all those lists were in UTF-8.

<figure>
[[/images/Screenshot_2020-08-06_23-15-47.png|Screen shot showing UTF-8 is working in the subject column in the article selector]]
<figcaption>
⯅ <strong>Article selector</strong>
for a local newsgroup gated from number of mailing lists
– note all the smileys in these English posts
<p>
</figcaption>
</figure>

<figure>
[[/images/Screenshot_2020-08-11_20-45-34.png|Screen shot showing UTF-8 is working in a text/plain post]]
<figcaption>
⯅ <strong>Plain-text UTF-8 article</strong>
from W3C’s public-html-ig-zh mailing list
– note correct line wrapping even though each double-width character is three bytes wide
<p>
</figcaption>
</figure>

<figure>
[[/images/Screenshot_2020-08-06_23-21-37.png|Screen shot showing UTF-8 is working in the author column in the article selector]]
<figcaption>
⯅ <strong>Article selector</strong>
for fr.lettres.langue.francaise
– note correct alignment of subject headings even though some author names contain single-width non-ASCII characters that are two bytes wide
<p>
</figcaption>
</figure>

<figure>
[[/images/Screenshot_2020-08-06_23-22-09.png|Screen shot showing experimental support for conversion from ISO Latin1–class character sets to UTF-8]]
<figcaption>
⯅ <strong>Plain-text ISO-8859-15 article</strong>
from fr.lettres.langue.francaise
– note indicator at bottom left showing a conversion has been performed
<p>
</figcaption>
</figure>


------

1. That is, everything needed to read fr.*.
When I finally figure out if Chinese/Japanese groups still exist
I might find more urgency to support other character sets.
2. The likes of Big5, EUC-JP, Shift_JIS, etc.
3. We could argue that bare termcap/terminfo is more accessible (in the sense that it plays nicer with accessibility software), though.

