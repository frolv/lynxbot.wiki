LynxBot has basic support for text-based giveaways.

## Contents

0. [About](#about)
1. [Setup](#setup)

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

There are two files within the `giveaways` subdirectory of the bot.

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
