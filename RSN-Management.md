### NOTE

**The LynxBot wiki is no longer maintained. Information found here may be
out of date.**

**See the** [LynxBot Manual](https://frolv.github.io/lynxbot/manual/index.html)
**for the latest LynxBot documentation.**

---

LynxBot can store Runescape usernames for peoples' Twitch accounts.

The stored usernames can then be used in commands that require a RSN, such as
`$ehp` or `$level`.

## Contents

0. [Managing your RSN](#managing-your-rsn)
  0. [Set a RSN](#set-a-rsn)
  1. [Check your RSN](#check-your-rsn)
  2. [Delete your RSN](#delete-your-rsn)
  3. [Change your RSN](#change-your-rsn)
1. [Using stored RSNs](#using-stored-rsns)
  0. [Using your RSN](#using-your-rsn)
  1. [Using another person's RSN](#using-another-persons-rsn)

## Managing your RSN

All RSN management is done through the `$rsn` command.

### Set a RSN

#### Syntax:
```
$rsn set RSN
```

This will set your RSN the value of the argument `RSN`.

The `set` option can only be used if you do not already have a RSN set.
If you wish to change your RSN after it has been set, use `$rsn change`.

### Check your RSN

#### Syntax:
```
$rsn check [NICK]
```

The `check` option is used to check a user's RSN.

If `NICK` is not given, it will return the RSN of the person who
used the command.

Otherwise, it will return the RSN saved for the user given by `NICK`.

### Delete your RSN

#### Syntax:
```
$rsn del
```

The `del` option deletes all your saved RSN data.

### Change your RSN

#### Syntax:
```
$rsn change RSN
```

The `change` option changes your saved RSN to the value of `RSN`.

It can only be used if you already have a RSN set.
If you are setting a RSN for the first time, use `$rsn set`.

## Using stored RSNs

The saved RSNs of users can be used in the bot commands
`$ehp`, `$level` and `$cml`.

### Using your RSN

Your saved RSN can be accessed in these commands through the period keyword `.`.

Simply use a period where you would normally put a RSN and your RSN will be
substituted into the command.

Example:
```
$ehp .
```

This will lookup your saved RSN and return its EHP stats.

### Using another person's RSN

To use another person's saved RSN in a command, the `-n` flag must be specified.

Then, insert the person's Twitch username in place of the RSN in the command
and it will be substituted for their saved RSN.

Example:
```
$level -n slayer trancemusicforlife
```

This will look up the RSN associated with the Twitch account
`trancemusicforlife` and fetch the slayer level of that Runescape account.
