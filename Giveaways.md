### NOTE

**The LynxBot wiki is no longer maintained. Information found here may be
out of date.**

**See the** [LynxBot Manual](https://frolv.github.io/lynxbot/manual/index.html)
**for the latest LynxBot documentation.**

---

LynxBot has basic support for text-based giveaways.

## Contents

0. [About](#about)
1. [Setup](#setup)
2. [Setgiv](#setgiv)

## About

LynxBot can automatically giveaway items from a text file. These are typically
some sort of codes or product keys, such as codes for OSBuddy pro, for which
this feature was designed. These items are posted by the bot into the chat
whenever certain conditions are met.

There are two different giveaway types:

0. Timed

  A timed giveaway continually posts items in the chat after an approximate
  time period, specified by the bot owner. There is a slight variation in the
  exact time the item is posted to make it more unexpected.

1. Followers

  A follower giveaway posts an item in the chat every time the channel gains
  a certain amount of followers. This is based off TOTAL channel followers.
  Therefore, people continuously following and unfollowing will have no effect.

  The bot tracks followers via the Twitch API, which only updates once every
  few minutes. Do not be alarmed if the item is not posted instantly.

## Setup

There are two files within the `giveaways` subdirectory of the bot's config
directory.

[giveaway-settings.txt](/frolv/lynxbot/blob/master/giveaway/giveaway-settings.txt)
stores the settings for the giveaways.

It is laid out as follows:
```
active = false
followers = true
numfollowers = 10
timer = false
mins = 15
```

`active` is the global giveaway toggle switch. If set to `true`, the bot will
be able to perform giveaways.

`followers` is the toggle for follower giveaways.

`numfollowers` is the follower threshold for a follower giveaway to occur.

`timer` is the toggle for timed giveaways.

`mins` is the approximate time period, in minutes, at which a timed giveaway
will occur.

The other file in the directory,
[giveaway.txt](/frolv/lynxbot/blob/master/giveaway/giveaway.txt), stores the
items to be given away, one per line.

## Setgiv

#### Syntax
```
$setgiv [-ft] [-n AMOUNT] on|off|check
```
#### Description

The `$setgiv` command is used to modify the giveaway settings while the bot is
running.

By default, setgiv will modify the master giveaway setting.
Through the `-f` and `-t` flags, you can use it to modify the status of follower
and timed giveaways, respectively. Combining either of these flags with the `-n`
option allows you to set the limit at which a giveaway occurs (e.g. 5 followers,
20 mins).

The three settings are:

* `on` - enable the giveaway
* `off` - disable the giveaway
* `check` - print giveaway status

#### Options

* `-f` - followers

  Change the follower giveaway setting.

* `-t` - timed

  Change the timed giveaway setting.

* `-n AMOUNT` - amount

  Change a giveaway limit to the value of `AMOUNT`.
  Can only be used alongside `-f` or `-t` option.

#### Examples

0. Turn giveaways on
  ```
  $setgiv on
  ```

  This activates the master giveaway setting. Individual settings such as
  followers and timed may still be inactive.

1. Turn follower giveaways on
  ```
  $setgiv -f on
  ```

  This enables follower giveaways to occur at the saved follower limit.

2. Turn timed giveaways off
  ```
  $setgiv -t off
  ```

  This disables timed giveaways.

3. Set timed giveaways to occur every 10 minutes
  ```
  $setgiv -t -n 10 on
  ```

  This starts timed giveaways which happen every 10 minutes, overwriting the
  previous time limit.

4. Check the status of giveaways
  ```
  $setgiv check
  ```

  This will print a message detailing the status of all giveaway settings.
