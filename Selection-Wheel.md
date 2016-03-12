The Selection Wheel is a feature of LynxBot which allows it to randomly select
items from various categories.

The implementation of the Selection Wheel is defined entirely in the file
[wheel.json](/frolv/lynxbot/blob/master/json/wheel.json).

## Contents

0. [Usage](#usage)
1. [Setup](#setup)

## Usage

The Selection Wheel is used by typing the command specified in the `wheelcmd`
field of [wheel.json](/frolv/lynxbot/blob/master/json/wheel.json).
In this example, it would be activated through the command `$swheel`.

Typing the command by itself prints a basic usage message composed of the
fields `wheelname`, `wheeldesc` and `wheelusage`. In this case it would be
`Selection Wheel: Selects items at random from various categories. Use "$swheel"
followed by the name of a category, or "$swheel check"`.

## Setup

There are six required parameters for the Selection Wheel. These are as
follows:

0. `wheelactive`

  This is a boolean toggling whether the Selection Wheel is active.

1. `wheelname`

  This is a string containing the name of the Selection Wheel.

2. `wheelcmd`

  This is a string containing the chat command which activates the Selection
  Wheel. It is given without the leading dollar sign.

3. `wheeldesc`

  This is a string containing the description of the Selection Wheel.

4. `wheelusage`

  This is a string detailing the usage of the Selection Wheel.
  Typically, it will describe which categories are available to choose from.

5. `wheelcooldown`

  This is a number representing the time period which a user must wait after
  using the Selection Wheel before they can use it again.

After these parameters is an object named `categories` which contains all the
categories available to choose from.

Each category is an array of strings, each representing an item. 
