The obvious issue:
* The [project on sourceforge](https://sourceforge.net/projects/trn/) seems dead; the mailing list seems dead
* The latest “test” release was from 10 years ago

Random issues gleaned from a quick grep at the source code:
* charset isn’t look at, at all
* doesn’t mention unicode or utf so it probably has no knowledge of these

Random usability issues from using it:
* help screens are hard to navigate and you can’t save or pipe the help screens

The alternatives:

Option | trn | tin | nn
------ | --- | --- |------------
Build experience | antiquated and hard to understand¹ | ok² | broken³ (has to be fixed by hand)
First impression of UX | ok, bearable | extremely annoying and hard to use⁴ | ok, bearable
MIME support | broken if not using NNTP⁵ | works but very annoying/unhelpful⁴ | ok, bearable
Unicode support | broken³ | not sure because UX is too bad | completely broken⁷
Help system | inaccurate info, bad UI | |
Config files | badly documented | | 

1. Perl-style interactive Configure
2. GNU configure
3. Weird CPP-based makefile template – it has a Linux option but errors out immediately because the CPP templating was done wrong
4. Randomly launches unwanted programs like the web browser; answering _no_ often produces random, undesired effects (often the opposite of what you told it to do)
5. All multipart articles display as blank if reading from local news spool
6. Classic mojibake; often a few characters display correctly but the rest is garbage
7. Worse than mojibake, it treats everything outside the ASCII printable range as control codes so everything (except ASCII) looks like garbage

It looks like [Debian is sort of maintaining it](https://salsa.debian.org/debian/trn4) so it’s not completely dead. [Ubuntu’s copy of the Debian tarball](https://packages.ubuntu.com/eoan/trn4) shows they have incorporated 9 patches, one of which deal with the header MIME decoder (conflicts with mine) but none of which deals with UTF-8