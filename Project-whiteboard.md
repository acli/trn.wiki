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
Build experience | antiquated and hard to understand | ok | broken (has to fix by hand)
First impression of UX | ok, bearable | extremely annoying and hard to use¹ | ok, bearable
MIME support | broken if not using NNTP² | works but very annoying/unhelpful¹ | ok, bearable
Unicode support | broken³ | not sure because UX is too bad | completely broken
Help system | inaccurate info, bad UI | |
Configuration system | badly documented | | 

1. Randomly launches unwanted programs like the web browser, answering no often does an unwanted, unhelpful thing
2. All multipart articles display as blank if reading from local news spool
3. Classic mojibake