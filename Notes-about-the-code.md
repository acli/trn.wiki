Basic screen I/O
- uses bare termcap/terminfo, not curses
- output goes to stdout with FLUSH macro: printf("foo\n") FLUSH;
- reposition cursor: s_goxy(x, y); 

Article display
- do_article() in art.c – grep “normal line”
- it seems to output characters one byte at a time :-/
- to investigate: putsubstchar() in charsubst.c