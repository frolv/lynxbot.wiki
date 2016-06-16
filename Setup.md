### NOTE

**The LynxBot wiki is no longer maintained. Information found here may be
out of date.**

**See the** [LynxBot Manual](https://frolv.github.io/lynxbot/manual/index.html)
**for the latest LynxBot documentation.**

---

This page explains how to set up LynxBot to run on your machine.

## Contents

0. [Installation](#installation)
  0. [Linux](#linux)
  1. [Windows](#windows)
1. [Setup Guide](#setup-guide)

## Installation

### Linux

0. Linux-based binary releases will not be provided. Instead, you must compile
  LynxBot from source.

  LynxBot depends on libcurl and libcrypto. These should already be installed
  as part of your distribution.

1. Download the latest LynxBot source from the
  [Releases](https://github.com/frolv/releases) page or via
  `git clone https://github.com/frolv/lynxbot.git`.

2. `cd` into the lynxbot directory and run `make` followed by `./install.sh`.

3. `lynxbot` will be installed to `~/bin/` and all configuration files will be
  placed in `~/.lynxbot/`.

### Windows

0. Download the latest LynxBot binary release from the
  [Releases](https://github.com/frolv/releases) page and extract the contents
  of the package to a directory.

## Setup Guide

0. In order to use LynxBot, you will have to create a new account on
  [Twitch](https://twitch.tv) on which to run it.

1. To login to Twitch IRC, the bot does not use its Twitch password, but rather
  an **oauth token** as authentication. You can generate an oauth token for your
  account through [twitchapps](https://twitchapps.com/tmi). Login using the
  account you made for the bot and the site will automatically generate a token
  for you. You can confirm your account is connected by checking the
  Connections page of your settings on Twitch.

2. After you have Twitch account and an oauth token, open up
  [settings.txt](/frolv/lynxbot/blob/master/settings.txt)
  (`~/.lynxbot/settings` on Linux, `%lynxbot_dir%\settings.txt` on Windows).
  Enter the name of your account, the channel you wish to join (typically your
  Twitch username prepended with a `#`) and the oauth token, including the
  `oauth`, in their respective fields.

3. You can now lauch the `lynxbot` application and it will join your channel,
  ready for use.

4. If you are interested in customizing the bot for your purposes, take the
  time to read through the rest of this wiki to see what you can do.
