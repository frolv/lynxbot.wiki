### NOTE

**The LynxBot wiki is no longer maintained. Information found here may be
out of date.**

**See the** [LynxBot Manual](https://frolv.github.io/lynxbot/manual/index.html)
**for the latest LynxBot documentation.**

---

LynxBot supports user-defined commands which print a string of text when used.
Like default commands, they all begin with a dollar sign `$`.

Custom commands are stored in the file [customcmds.json](https://github.com/frolv/lynxbot/blob/master/json/customcmds.json), 
and can be edited there.

However, it is preferable to add and modify custom commands through the
built in `$addcom`, `$editcom` and `$delcom` commands, which are detailed
below.

## Contents

0. [Addcom](#addcom)
1. [Editcom](#editcom)
2. [Delcom](#delcom)
3. [Manual Editing](#manual-editing)

## ADDCOM

#### Syntax
```
$addcom [-c COOLDOWN] COMMAND RESPONSE
```

#### Description

The `$addcom` command is used to add a new custom command.

`COMMAND` is the keyword which activates the command. It should be specified
without the leading dollar sign. It cannot be identical to any of the
[default commands](https://github.com/frolv/lynxbot/wiki/Default-Commands) or
any existing custom command.

`RESPONSE` is the string to print when the command is used.

The cooldown of the command will be 15 seconds by default.
A different cooldown can be provided through the `-c` option.

#### Options

* `-c COOLDOWN` - cooldown

  Set the cooldown of the command to `COOLDOWN` seconds.

#### Examples

0. No cooldown specified
  ```
  $addcom hi Hello, world!
  ```

  This creates a new custom command called `hi` with the response
  `Hello, world!` and the default 15 second cooldown. It can be activated by
  typing `$hi` in the chat. Note that the dollar sign is implicitly added.

1. With cooldown
  ```
  $addcom -c 60 cd This command has a 60 second cooldown.
  ```

  This creates a command called `cd` with a 60 second cooldown and the response
  `This command has a 60 second cooldown`.

## EDITCOM

#### Syntax
```
$editcom [-c COOLDOWN] COMMAND [RESPONSE]
```

#### Description

The `$editcom` command edits an existing custom command.
Either the response or the cooldown, or both, can be edited.

All variables are the same as in `$addcom`, except that `COMMAND` must be the
name of an existing custom command. At least one of `COOLDOWN` or `RESPONSE`
must be provided.

#### Options

* `-c COOLDOWN` - cooldown

  Change the cooldown of the command to `COOLDOWN` seconds.

#### Examples

For the examples below, assume a custom command `hi` exists with a 15s
cooldown.

0. Editing response only
  ```
  $editcom hi hey wassup hello
  ```

  This changes the reponse of the command `hi` to `hey wassup hello`.

1. Editing cooldown only
  ```
  $editcom -c 60 hi
  ```

  This changes the cooldown of `hi` to 60 seconds.

2. Editing both response and cooldown
  ```
  $editcom -c 60 hi hey wassup hello
  ```

  This performs the actions of both previous examples in a single command.

## DELCOM

#### Syntax
```
$delcom COMMAND
```

#### Description

`$delcom` deletes a previously added custom command.

`COMMAND` is the name of the command without the leading dollar sign.

#### Examples

0. Standard use, assuming command `hi` exists
  ```
  $delcom hi
  ```

  This deletes the command `hi`.

## MANUAL EDITING

All custom commands are stored in the file
[customcmds.json](https://github.com/frolv/lynxbot/blob/master/json/customcmds.json), in an array called `commands`.

The format of a command object is as follows:
``` json
{
	"cmd" : "command",
	"cooldown" : 30,
	"response" : "response"
}
```

`command` and `response` are strings, and `cooldown` is a number.
