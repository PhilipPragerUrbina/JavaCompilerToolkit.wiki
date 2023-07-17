# LGDL(Lexicographer grammar definition language)
One of the grammar definition languages bundled with JCT is LGDL. 

## Syntax
### Comments
C style line comments: `//This is a comment`
### Token declaration
Define tokens like this: `token_name:priority={regex};`

Priority: This is when the token is tokenized. Lower is earlier(Can be negative). For example the operator "==" should be tokenized before "=".

Token Name: Alphanumerical identifier for your token. If the token name is "ignored", it will discard(For things like comments).

Regex: Normal regex used for identifying your token. It may contain up to 1 capture group, which is the token's value. Make sure to test for conflicts, this may need some tweaking.

Supports lookaheads and look behinds. Make sure to use these, since characters actively matched to a pattern will not be available to be matched by another pattern.

Examples:
* `ignored:-1={\/\/.*\n}; // Comment`
* `String:0={\"([^\"]+)\"};` Must have priority before other tokens to avoid tokenizing inside of a string.
* `Float:1={(\d+\.\d+)};` 
* `int:2={(\d+)(?!\.)};` Int uses lookahead to avoid tokenizing floats.
* `open_paren:2={\{};`

### Grammar
Create a top-level rule with the syntax: `rule_name->rule_body;`

You can then reference this rule name within the rules. 

Important: Specify the entry point with a rule named start: `start->rule_body;`

### Rules

Group together expressions into a single expression with parenthesis: `(grouped_expression)`

Match multiple expressions in order with the comma: `A,PLUS,B`

Match a token or another top-level rule using its name: `PRINT,PAREN_OPEN,EXPRESSION, PAREN_CLOSE, SEMICOLON`

Specify multiple options with the or: `A|B|C|D`. Comma takes precedence, so `A|B,C` is equivalent to `(A|B),C` not `A|(B,C)`

WARNING: Grouping is recommended to be used heavily, to make grammars more readable,

Specify repetition with the plus(at least once) and the star(any amount of times) after an expression: `(FOO)+,OR*`

Make an expression optional by putting a question mark after it: `Semicolon?`

Combine all of these to create your rule! 

Example: `call -> primary, ( (OPEN_PAREN, arguments?, CLOSE_PAREN) | (DOT, IDENTIFIER) )* ;`

### Save names
In the end, you will want to parse things into an AST(Abstract syntax tree), so you need to specify which parts of your grammar correspond to a node in the AST and what that node will be called. 

You can do this by attaching a save name to a group: `[save_name](stuff_to_save)`

Everything directly in that group will be saved as part of that node, any saved nodes within will be children.

Add a <- to the front of the save block, to tell it to also save the previous expression as well, when saving repeating values.
Very useful for binary expressions!
Example: `binary-> number , <-[binary](operator, number)*;`

### Combining rules together
Put your rules together to make a full grammar!

Simple calculator:

`start->expression;
expression->term`

WIP.
TODO left recursion.



