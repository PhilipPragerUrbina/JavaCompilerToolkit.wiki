# LGDL(Lexicographer grammar definition language)
One of the grammar definition languages bundled with JCT is LGDL. 

## Syntax
### Comments
C style line comments: `//This is a comment`
### Token declaration
Define tokens like this: `token_name:priority={regex}`

Priority: This is when the token is tokenized. Lower is earlier(Can be negative). For example the operator "==" should be tokenized before "=".

Token Name: Alphanumerical identifier for your token. If the token name is "ignored", it will discard(For things like comments).

Regex: Normal regex used for identifying your token. It may contain up to 1 capture group, which is the token's value. Supports lookaheads and look behinds. Make sure to test for conflicts, this may need some tweaking.

Examples:
* `ignored:-1={\/\/.*\n} // Comment`
* `String:0={\"([^\"]+)\"}` Must have priority before other tokens to avoid tokenizing inside of string
* `Float:1={(\d+\.\d+)}`
* `int:2={(\d+)(?!\.)}`
