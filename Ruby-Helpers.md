# Helpers Ruby Object
## Class Methods (class Helpers)

### getLastCharacter(string)
Retrieves the last character of a string.

Params:
 + string (String): String that is used to retrieve the last character

Raises `TypeError` if the string is the wrong type.

Returns the last character of `string`.

### removeLastCharacterIf(string, character)
Remove the last character of a string if the character is a given definition.

Params:
 + string (String): The string to remove a character from
 + character (String): The character to remove from the string

Raises `TypeError` if `character` is the wrong type.

Returns the newly edited string with the removed character.

### removeMultipleLastCharacterIf(string, characters)
Remove the multiple last characters of a string if the character is a given definition.

Params: 
 + string (String): The string to remove a character from
 + characters (Array): The characters to remove from the string

Raises `TypeError` if `characters` is not an array.

Returns the newly edited string with the removed characters.

### replaceAllCharacter(string, pattern, replacement)
Replaces all characters in a string.

Params: 
 + string (String): The string to remove a character from
 + pattern (String): the pattern to be replaced
 + replacement (String): The replacement string to be used when the pattern is found

Raises `TypeError` if `string`, `pattern`, or `replacement` is the wrong type.

Returns the newly edited string with `pattern` being replaced by `replacement`.
