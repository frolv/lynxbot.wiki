### NOTE

**The LynxBot wiki is no longer maintained. Information found here may be
out of date.**

**See the** [LynxBot Manual](https://frolv.github.io/lynxbot/manual/index.html)
**for the latest LynxBot documentation.**

---

LynxBot automatically moderates your channel and times out people who break
certain rules. In order to make use of this feature, the account running
LynxBot must be a moderator in the channel.

Channel moderators and subscribers are exempt from auto-moderation.

## Contents

0. [Rules](#rules)
1. [URL Moderation](#url-moderation)
  0. [Whitelist](#whitelist)
  1. [Permit](#permit)

## Rules

The rules for LynxBot's automatic moderation are listed below. Any message
violating a rule results in a timeout for the user. The length of the timeout
grows with the number of offenses the user has committed. On the sixth offense,
the user is permanently banned from the channel.

0. Message length

  All chat messages must be shorter than 300 characters.

1. Spammed words

  A word cannot be spammed repeatedly.

2. Spammed characters

  A single character cannot be spammed repeatedly.

3. Capital letters

  Messages longer than 24 characters cannot contain mostly capital letters.

4. URLs in chat

  See below.

## URL Moderation

Posting URLs in the chat is not allowed unless the site is whitelisted or the
user is given a permit.

#### Whitelist

Whitelisted sites are stored in
[whitelist.txt](/frolv/lynxbot/blob/master/whitelist.txt), one per line.

They can be added directly to the file or through the `$whitelist` command.

The syntax for the `$whitelist` command is as follows:
```
$whitelist SITE
```

#### Permit

A user can be given permission to post a single URL through the `$permit`
command.

Syntax:
```
$permit USERNAME
```
