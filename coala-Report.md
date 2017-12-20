# Initial findings

https://travis-ci.org/biscuitsnake/discord.py

https://clbin.com/mNnbW

Status: Red

## File types

Which file extensions did you enable linting, and which bears were used?

| Ext.  | Bears used
| ----- | -----------
| .*    | FilenameBear, InvalidLinkBear, coalaBear
| .yml  | YAMLLintBear, LineLengthBear
| .rst  | LineLengthBear, RSTcheckBear, reSTLintBear
| .py   | PycodestyleBear
| .md   | LineLengthBear, MarkdownBear

Which file types are not supported?

None

## Errors

http://dumptext.com/NYDqsfUm

## Auto-Fixes

https://clbin.com/AHpep
https://clbin.com/4J8on

https://github.com/biscuitsnake/discord.py/blob/coala-ci-patches/AHpep
https://github.com/biscuitsnake/discord.py/blob/coala-ci-patches/4J8on

Problems not fixed: InvalidLinkBear, PycodestyleBear, LinelengthBear, RSTcheckBear and reSTLintBear

Problems fixed: FilenameBear, YAMLLintBear, MarkdownBear

From this it is clear that actual code is difficult to fix.
