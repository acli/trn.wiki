utf.c/utf.h is a newly written, unit-testable unit created to implement logic related to UTF8 handling. The interface should remain relatively stable even if other character sets are later supported.

## Exported functions

### at_norm_char(const char *s)
Drop-in replacement for the AT_NORM_CHAR macro in util.h. Checks whether the (UTF8) character at *s is a “normal” character (i.e., should not be replaced by a space). Returns 1 if the character at *s is “normal”, 0 if not.

### byte_length_at(const char *s)
Determines how many bytes the (UTF8) character at *s takes up. Returns an integer from 0 to 6.

### visual_width_at(const char *s)
Determines how many character cells the (UTF8) character at *s takes up on screen. Returns an integer from 0 to 2.

### visual_length_of(const char *s)
Determines how many character cells the (UTF8) string at s takes up on screen. The byte equivalent is just strlen.

### insert_utf8_at(char *s, unsigned long c)
Inserts one UTF8 character at the buffer pointed to by s. Caller must ensure there is enough space for the worst-case of 6 bytes. This is used for implementing numerical character references.

### code_point_at(const char *)
Returns the Unicode code point for the character at *s. Returns the Unicode code point as an unsigned long, or INVALID_CODE_POINT if s is NULL or if *s contains a bit pattern that’s invalid for UTF8.

### put_char_adv(char **sp)
Displays one UTF8 character at **sp, then increments the pointer sp by the number of bytes the character takes up. Returns the number of character cells the character takes up.

## Exported constants
### INVALID_CODE_POINT
An all-1 bit pattern representing an invalid code point.

## Unit tests
All functions in utf.c have unit tests in tests/test_utf8.c although the test cases are probably not comprehensive enough.