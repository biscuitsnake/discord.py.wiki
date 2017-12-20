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

https://github.com/biscuitsnake/discord.py/blob/coala-ci-patches/with-whitespace.diff

https://github.com/biscuitsnake/discord.py/blob/coala-ci-patches/sans-whitespace.diff

Problems not fixed: InvalidLinkBear, PycodestyleBear, LinelengthBear, RSTcheckBear and reSTLintBear

Problems fixed: FilenameBear, YAMLLintBear, MarkdownBear

From this it is clear that actual code is difficult to fix.

# Manual lint removal results

https://travis-ci.org/biscuitsnake/discord.py/builds/319327214

https://github.com/biscuitsnake/discord.py/tree/coala-ci-v2

Status: Red

## File types

Which file types did you succeed to lint (clean)?

.py and .m files

Which file types still have errors?

None

Which bears still report errors?

InvalidLinkBear

## Analysis

Problems were broken links, which I have no control over.

## Error log

    discord/voice_client.py

    |496| ············player·=·await·voice.create_ytdl_player('https://www.youtube.com/watch?v=d62TYemN6MQ')

    |   | [NORMAL] InvalidLinkBear:

    |   | Broken link - unable to connect to https://www.youtube.com/watch?v=d62TYemN6MQ (HTTP Error: 404)




    discord/http.py

    |49| ····BASE·=·'https://discordapp.com/api/v6'

    |  | [NORMAL] InvalidLinkBear:

    |  | Broken link - unable to connect to https://discordapp.com/api/v6 (HTTP Error: 404)