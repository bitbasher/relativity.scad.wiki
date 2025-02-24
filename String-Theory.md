This library is a spin off of [Relativity](https://www.thingiverse.com/thing:349943), Carl Davidson's OpenSCAD "relativity" library.

Note that strings are indexed from zero to len(string), so for string "abc", the length is 3 but string[0]='a', and the last character of the string is string[len(string)-1] = 'c'.

The library includes the following functions:  

    before(string, end)
       // result = before("this is text", 3); // result is "this", not "thi"
    after(string, start)
       // result = after("this is text", 8); // result is "text", not " text"
    between(string, start, end)
       // make a new string from string[start] up to the character before start[end].
       //result = between("this is text", 6, 7); // result is "is", not "" and not "is "
    substring(string, start, length)
       // take "length" characters beginning at string[start] and return them as a new string.
    upper(string)
       // result = upper( "This IS a tEST." ); // THIS IS A TEST.
    lower(string)
       // result = lower( "This IS a tEST." ); // this is a test.
    title(string)
       // capitalize all words ignoring case of characters in each word after the first
       // result = title( "This IS a tEST." ); // This IS A TESt.
    is_empty(string)
       // returns true if string is ""
    is_null_or_empty(string)
    is_null_or_whitespace(string)
    equals(this, that, ignore_case=false)
    starts_with(string, start, ignore_case=false)
    ends_with(string, end, ignore_case=false)
    reverse(string)
    trim(string)
    parse_int(string, base)
    parse_float(string)
    tokenize(string, index)
    join(strings, delimiter)
    split(string, seperator=" ", ignore_case = false)
    index_of(string, goal, ignore_case=false, regex=false)
    contains(string, substring, ignore_case=false, regex=false)
    replace(string, replaced, replacement, ignore_case=false, regex=false)
    grep(string, pattern)
    peg(string, grammar) 

All functions are compatible with the latest production release of OpenSCAD, 2015.03. No dev release needed. For those still using version 2014.03, you can still use the older version of the library by checking the project history on Github.

Code shares its repository with relativity.scad: https://github.com/davidson16807/relativity.scad/blob/master/strings.scad  

11/5/2022 Here's all y'all's reminder to go out and vote soon. The development phase of strings.scad has completed successfully for sometime now. To make it official: this project will remain in maintenance mode for the foreseeable future. I am still gladly accepting pull requests for fixes and features, however users may have to expect long response times. If anyone would like to help out in maintaining the project, let me know [here](https://github.com/davidson16807/relativity.scad/issues/22) and I can make arrangements. In the meantime, I have taken several suggestions and pull requests from the past few years and have made a new release. Big thanks goes to [Bradk3](https://www.thingiverse.com/bradk3/designs) for his suggested implementation of title case conversion, and [TheHeadlessSourceMan](https://www.thingiverse.com/theheadlesssourceman/designs) for his suggested implementation for float parsing. Both are now implemented in the latest version as "title(string)" and "parse_float(string)".

2/2/2015 That right woodchuck chuckers, it's Groundhog's Day. A new function has been added, called peg(). This function offers support for [parsing expression grammars](https://github.com/PhilippeSigaud/Pegged/wiki/PEG-Basics). Parsing expression grammars allow you to create your own mini programming languages within OpenSCAD. The engine is currently too slow to describe complex languages using Backus-Naur form, but for now you can specify grammars using an intermediate format that uses nested lists. Look to _rx_peg in the string.scad source code for an example grammar - this is the grammar used within strings.scad to describe regular expressions. You can also find some nacent documentation available [here](https://github.com/davidson16807/relativity.scad/wiki/String-Theory)

3/17/2015 Happy Patty's Day. Thanks to new functionality in 2015.03, all string processing functions return a list of strings, where appropriate; e.g. grep() now returns a list of strings matching the input regex.  

11/27/2014 Thanksgiving update. Regex now supports negative character sets ("[^aeiou]"), character ranges ("[a-z]"), and curly bracket repetition (".{2,3}").   

11/13/2014 Added regular expression engine. The engine supports all basic regex operators ("|", "*", "+", "?", "."), anchors ("^", "$"), character sets ( "[...]"), metacharacters ("d","s", "w"), parentheses, and operator precedence. Regex functionality is exposed where ever there is a "regex" parameter flag in a method's signature, and of course, through grep().