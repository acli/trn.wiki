Basic screen I/O
- uses bare termcap/terminfo, not curses
- output goes to stdout with FLUSH macro: printf("foo\n") FLUSH;
- reposition cursor: s_goxy(x, y); 

Article selector
- article_selector() in rt-select.c
- display_page() in rt-page.c
- print_lines() is used for the help screen but not on the actual selection page
- display_subject()? ← yes, this is it, grep for "%s%3d (it’s the else statement) → compress_from() in rt-util.c

Article display
- do_article() in art.c – grep “normal line”
- it seems to output characters one byte at a time :-/
- to investigate: putsubstchar() in charsubst.c
