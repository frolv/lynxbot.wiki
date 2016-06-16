### NOTE

**The LynxBot wiki is no longer maintained. Information found here may be
out of date.**

**See the** [LynxBot Manual](https://frolv.github.io/lynxbot/manual/index.html)
**for the latest LynxBot documentation.**

---

Recurring messages are messages posted automatically by the bot at a given time
period. The bot can store up to five recurring messages. They are managed via
the `$addrec` and `$delrec` commands.

## Contents

0. [Addrec](#addrec)
1. [Listrec](#listrec)
2. [Delrec](#delrec)
3. [Setrec](#setrec)
3. [Manual Editing](#manual-editing)

## ADDREC

#### Syntax
```
$addrec [-c COOLDOWN] MESSAGE
```

#### Description

The `$addrec` command adds a new recurring message, specified by the argument
`MESSAGE`.

The message will be posted at a 5 minute interval by default.
A different cooldown can be provided through the `-c` option.

#### Options

* `-c COOLDOWN` - cooldown

  Set the cooldown of the recurring message to `COOLDOWN` minutes.
  The cooldown must be a multiple of 5 minutes and no longer than 60 minutes.

#### Examples

0. Adding a recurring message with cooldown
  ```
  $addrec -c 15 Remember to follow me on Twitter.
  ```

  This adds the recurring message `Remember to follow me on Twitter` at a 15
  minute interval.

## LISTREC

#### Syntax
```
$listrec
```

#### Description

The `$listrec` command lists all recurring messages currently stored.
They are listed in the format `ID: MESSAGE`, where `ID` is a number serving
as an identifier for the message. This is required for use with the `$delrec`
command.

## DELREC

#### Syntax
```
$delrec ID
```

#### Description

The `$delrec` command deletes a recurring message.

`ID` is the idenfitier for the message. This can be obtained by using
`$listrec`.

#### Examples

0. Standard use
  ```
  $delrec 3
  ```

  This deletes recurring message #3.

## SETREC

#### Syntax
```
$setrec on|off
```

#### Description

The `$setrec` command activates and deactivates the broadcasting of recurring
messages.

#### Examples

0. Turn messages on
  ```
  $setrec on
  ```

  This enables recurring messages.

1. Turn messages off
  ```
  $setrec off
  ```

  This disables recurring messages.

## MANUAL EDITING

All recurring messages are stored in the file
[recurring.txt](/frolv/lynxbot/blob/master/recurring.txt), one per line.

Each line of the file contains two fields: first, the cooldown in minutes and
second, the message to print. These are separated by a space.

If more than five messages are added to the file, only the first five will be
read by the bot.
