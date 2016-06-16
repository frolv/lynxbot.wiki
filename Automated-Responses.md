### NOTE

**The LynxBot wiki is no longer maintained. Information found here may be
out of date.**

**See the** [LynxBot Manual](https://frolv.github.io/lynxbot/manual/index.html)
**for the latest LynxBot documentation.**

---

Unlike commands, which are specifically called by users, automated responses
are sent by the bot whenever it reads a certain string or pattern within a
chat message. This can be useful if there are certain questions which get
asked constantly and you wish to answer them without the use of a command.

All automated responses are stored in the file
[responses.json](/frolv/lynxbot/blob/master/json/responses.json).
They must be added and modified manually; there are no commands to do this.

## Contents

0. [Usage](#usage)

## Usage

The file [responses.json](/frolv/lynxbot/blob/master/json/responses.json)
stores all response objects in an array called `responses`.

The format of a response object is as follows:
```json
{
	"name": "not enough",
	"regex": "how ?(much|many|often)",
	"response": "not enough.",
	"cooldown": 10
}
```

There are four fields, all of which are required.

0. `name`

  This is a string serving as an identifier for the command. It is used to keep
  track of the command's cooldown. It cannot be identical to the name of any
  default command, custom command or other automated response.

1. `regex`

  This is the pattern that the bot will look for. It is a
  [regular expression](https://en.wikipedia.org/wiki/Regular_expression).
  If that sounds too complicated, you can simply use a normal word or phrase
  as the search pattern.

  The regex in the above example matches the word `how` followed by an optional
  space and one of the words `much`, `many` or `often`.

  Backslashes in the regex must be escaped (i.e. use `\\` instead of
  `\`).

2. `response`

  This is the message that the bot will post once a message matches the regex.
  All automated responses begin with `@nick, `, where `nick` is the name of
  the person whose message was matched.

  The above example responds with the message `@nick, not enough.`.

3. `cooldown`

  This is an integer representing the cooldown of the response.

There is no limit on the amount of automated reponses that can but added, but
note that every chat message will be tested against each of the patterns
(among other things), so there will eventually be an impact on performance if
you add large amounts.
