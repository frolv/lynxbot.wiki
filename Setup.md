This page explains how to set up LynxBot to run on your machine.

## Contents

0. [Setup Guide](#setup-guide)

## Setup Guide

0. First, download the latest LynxBot release from the [Releases]() page and extract the contents of the package to a directory.

1. In order to use LynxBot, you will have to create a new account on
  [Twitch](https://twitch.tv) on which to run it.

2. To login to Twitch IRC, the bot does not use its Twitch password, but rather
  an **oauth token** as authentication. You can generate an oauth token for your
  account through [twitchapps](https://twitchapps.com/tmi). Login using the
  account you made for the bot and the site will automatically generate a token
  for you. You can confirm your account is connected by checking the
  Connections page of your settings on Twitch.

3. After you have Twitch account and an oauth token, open up
  [settings.txt](/frolv/lynxbot/blob/master/settings.txt) in its base directory.
  Enter the name of your account, the channel you wish to join (typically your
  Twitch username prepended with a `#`) and the oauth token, including the
  `oauth`, in their respective fields.

4. You can now lauch the `lynxbot` application and it will join your channel,
  ready for use.

5. If you are interested in customizing the bot for your purposes, take the
  time to read through the rest of this wiki to see what you can do.
