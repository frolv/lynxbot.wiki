### NOTE

**The LynxBot wiki is no longer maintained. Information found here may be
out of date.**

**See the** [LynxBot Manual](https://frolv.github.io/lynxbot/manual/index.html)
**for the latest LynxBot documentation.**

---

LynxBot offers a set of default commands with various purposes.

In the examples below, all arguments passed to commands are written
in `CAPS`.  Optional arguments are surrounded by square brackets. Ellipses
`...` mean "one or more".

## Contents

0. [Regular Commands](#regular-commands)
  0. [EHP](#ehp)
  1. [Level](#level)
  2. [GE](#ge)
  3. [Calc](#calc)
  4. [CML](#cml)
  5. [8ball](#8ball)
  6. [Uptime](#uptime)
  7. [Active](#active)
  8. [Commands](#commands)
  9. [About](#about)
  10. [Help](#help)
  11. [Submit](#submit)
  12. [Duck](#duck)
  13. [Wheel](#wheel)
  14. [RSN](#rsn)
1. [Moderator Commands](#moderator-commands)
  0. [Strawpoll](#strawpoll)
  1. [Count](#count)
  2. [Whitelist and Permit](#whitelist-and-permit)
  3. [Addcom, Delcom and Editcom](#addcom-delcom-and-editcom)
  4. [Addrec, Delrec, Listrec and Setrec](#addrec-delrec-listrec-and-setrec)

## Regular Commands

These commands can be used by anyone.

### EHP

#### Syntax
```
$ehp [-n] [NAME]
```

#### Description

The `$ehp` command is used to check players' EHP.

`NAME` represents the in-game name of an Old School Runescape player. If it
is specified, the `$ehp` command will look up that player on Crystal Math
Labs and print their total EHP, EHP rank and EHP gained in the last week.

If `NAME` is not specified, the command will simply print a short explanation
of EHP, with a link to the Crystal Math Labs supplies calc page.

#### Options

* `-n` - nick

  Search by using a nick rather than a RSN.
  When this is set, the argument `NAME` is interpreted as a Twitch username
  and its corresponding RSN is used, if one has been set.

  See [RSN Management](https://github.com/frolv/lynxbot/wiki/RSN-Management)
  for more details.

### LEVEL

#### Syntax
```
$(level|lvl) [-n] SKILL NAME
```

#### Description

The `$level` command looks up a player on the Old School Runescape
hiscores and prints their level, rank and experience in the given skill.

`SKILL` represents one of the 24 skills in Old School Runescape, including
total level. Shorthand forms for skills can be used (e.g. runecrafting ->
rc).

`NAME` is the in-game name of an Old School Runescape player.

#### Options

* `-n` - nick

  Search by using a nick rather than a RSN.
  When this is set, the argument `NAME` is interpreted as a Twitch username
  and its corresponding RSN is used, if one has been set.

  See [RSN Management](https://github.com/frolv/lynxbot/wiki/RSN-Management)
  for more details.

### GE

#### Syntax
```
$ge ITEM
```

#### Description

The `$ge` command looks up the specified item on the OSBuddy exchange and
prints its current price.

`ITEM` represents the name of a tradeable item in Old School Runescape. If
the item name contains multiple words, either underscores or spaces can be
used as separators. For some of the more common items, shorthand names can be
used (e.g. Saradomin godsword -> sgs). All possible items are specified
within [itemids.json](/frolv/lynxbot/blob/master/json/itemids.json).

### CALC

#### Syntax
```
$calc EXPRESSION
```

#### Description

The `$calc` command evaluates the given expression and prints the result.

`EXPRESSION` is a mathematical expression containing a combination of
numbers, parentheses and the operators + - * /.

### CML

#### Syntax
```
$cml [-nu] [RSN]
```

#### Description

The `$cml` command is used to interact with players'
[Crystal Math Labs](http://crystalmathlabs.com) trackers.

When used without any arguments, the `$cml` command links the the CML homepage.

If `RSN` is given, the `$cml` command links to that player's CML page.

If the `-u` option is set, the player's CML tracker is updated instead.

#### Options

* `-n` - nick

  Search by using a nick rather than a RSN.
  When this is set, the argument `RSN` is interpreted as a Twitch username
  and its corresponding RSN is used, if one has been set.

  See [RSN Management](https://github.com/frolv/lynxbot/wiki/RSN-Management)
  for more details.

* `-u` - update

  Update the player's CML tracker.
  When this option is set, the CML tracker of the player whose RSN is provided,
  either directly or through Twitch username via the `-n` option, is updated.
  
  The argument `RSN` must be provided if the `-u` option is used.

### 8BALL

#### Syntax
```
$8ball QUESTION
```

#### Description

The `$8ball` command responds to a question with one of the typical Magic 8
Ball responses.

`QUESTION` is a sentence ending with a question mark (?).

Additional responses can be provided in the file
[extra8ballresponses.txt](/extra8ballresponses.txt), one per line.

### UPTIME

#### Syntax
```
$uptime
```

#### Description

The `$uptime` command posts how long the stream has been live.

### ACTIVE

#### Syntax
```
$active
```

#### Description

The `$active` command posts the most recent poll created by the `$strawpoll`
command in the chat.

### COMMANDS

#### Syntax
```
$commands
```

#### Description

The `$commands` command links to this page.

### ABOUT

#### Syntax
```
$about
```

#### Description

The `$about` command posts the version of LynxBot being run and links to the
main LynxBot repository.

### HELP

#### Syntax
```
$help CMD
```

#### Description

The `$help` command posts a link to the documentation of a LynxBot command.

`CMD` is the name of a bot command without the `$` (e.g. `ehp`, `sp`, etc.).

### SUBMIT

#### Syntax
```
$submit MESSAGE
```

#### Description

The `$submit` command submits a message to the streamer.

`MESSAGE` is the string of text that the user wishes to submit.

The Twitch username of the user and the message are saved in a plaintext file
on the bot owner's machine.

### DUCK

#### Syntax
```
$duck QUERY
```

#### Description

The `$duck` command searches DuckDuckGo with a given search term.

`QUERY` is the string to use in the search.

### WHEEL

See [Selection Wheel](https://github.com/frolv/lynxbot/wiki/Selection-Wheel).

### RSN

See [RSN Management](https://github.com/frolv/lynxbot/wiki/RSN-Management).

## Moderator Commands

These commands can only be used by chat moderators.

### STRAWPOLL

#### Syntax
```
$(strawpoll|sp) [-bcm] QUESTION | OPTION1 | OPTION2 | ...
```

#### Description

The `$strawpoll` command creates a poll on [strawpoll](http://strawpoll.me)
with the given question and options and posts a link to the poll in the chat.

If no flags are specified, the poll defaults to a single choice per voter and
no captcha.

`QUESTION` and all `OPTION`s are separated by pipes `|`. At least two options
must be provided.

#### Options

* `-b` - binary

  This creates a poll with 'yes' and 'no' as options.  If this flag is
  specified, no options can be given in the command call.

* `-c` - captcha

  This flag creates a poll which requires the user to solve a CAPTCHA in
  order to vote.

* `-m` - multi

  This flag allows voters to select multiple poll options.

#### Examples

0. No flags
  ```
  $strawpoll What should I eat for dinner? | Saltine crackers | Bread | Lasagna
  ```

  This creates a poll with the question "What should I eat for dinner?" and
  the options "Saltine crackers", "Bread" and "Lasagna".
  [See here](http://strawpoll.me/6572349).

1. Binary flag
  ```
  $strawpoll -b Should I do a 100m stake?
  ```

  This creates a poll with the question "Should I do a 100m stake?" and the
  options "yes" and "no".  Notice how no answers are specified in the call.
  [See here](http://strawpoll.me/6572366).

2. Multiple flags

  The following two calls are identical:
  ```
  $strawpoll -m -c Pick as many as you like | a | b | c | d
  $strawpoll -mc Pick as many as you like | a | b | c | d
  ```

  If multiple flags are provided they can either be separate or grouped.
  Both above calls will create a poll with the question "Pick as many as you
  like", and options "a", "b", "c" and "d".  In this poll, voters can select
  multiple options (`m` flag) and must solve a captcha to vote (`c` flag).
  [See here](http://strawpoll.me/6572393).


### COUNT

#### Syntax
```
$count start|stop|display
```

#### Description

The `$count` command is used to count chat messages. This is essentially a poll,
but one in which viewers can define their own options.

`$count start` begins a session of message counting. While the count is
running, any messages posted in the chat that begin with a plus `+` are
counted by the bot, with a maximum of one message per user.

`$count stop` ends the current count.

`$count display` displays the top 10 results from the previous count and the
number of votes for each, in descending order.

### WHITELIST and PERMIT

See [Moderation](https://github.com/frolv/lynxbot/wiki/Moderation).

### ADDCOM, DELCOM and EDITCOM

See [Custom Commands](https://github.com/frolv/lynxbot/wiki/Custom-Commands).

### ADDREC, DELREC, LISTREC and SETREC

See [Recurring Messages](https://github.com/frolv/lynxbot/wiki/Recurring-Messages).
