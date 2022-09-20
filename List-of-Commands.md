# List of all bot commands
This is a list of all commands in LunaLoop with their respective usage.

## Chatting
General commands used for chatting.

### echo
`Usage: echo [string]`

Sends an embeded message containing the inputted string.

### echodel
`Usage: echodel [string]`

Works the same as echo, deletes the command message as well.

### hello
`Usage: hello`

Responds with a random greeting.

### profile
`Usage: profile [@User]`

Displays some public information about the specified user.


## Goodies
Goodies are a form of "currency" that is passively gained while chatting.

### balance
`Usage: balance ; balance [@User]`

Display the balance of goodies of a specified user (if none is provided, displays your own balance).

### daily
`Usage: daily`

Redeem your daily amount of goodies (every 24h).

### transfer
`Usage: transfer [integer] [@User]`

Transfer a specified amount (positive integer) to another user. You are required to own the amount you are going to transfer.


## Math
Force the bot to do its math homework and give you a solution to your specified request.

### checklove
`Usage: checklove [@User] [@User]`

Returns the "compatibility" of two users depending on their respective User IDs.

### checktruth
`Usage: checktruth [string]`

Returns a truth-value for a given string. The truth value is calculated by converting the string into base64 and doing some math on it.

### convert
`Usage: convert [number] [initial unit: string] [goal unit: string] ; convert list`

Converts a number from one to another unit of measurement (only works with units in the same group: temperature, length, volume, ...).

### flip
`Usage: flip`

Simulates a coin flip and returns either 'Heads' or 'Tails'.

### pickrandom
`Usage: pickrandom [string] [optional: string] [optional: string] [optional: string] [optional: string] {...]

Picks a random string from a provided list of strings (strings are seperated by spaces!) and returns its value.

### roll
`Usage: roll [integer] [integer] ; roll [string] ; roll`

Simulates a rolling dice. You have to specify the amount of rolls and the sides of the die. You can specify inside a string with 'd' as a seperator (example: 4d20 -> rolls a 20-sided die, four times). If no arguments are supplied a six-sided die will be rolled one time.

### ynm
`Usage: ynm [string]`

Randomly returns 'yes', 'no' or 'maybe' as a response to user-provided string.


## Social
Commands useful for performing social interactions with other users or the bot.

### boop
`Usage: boop [@User]`

Sends a gif containing a nose-boop directed at a specified user.

### date
`Usage: date [@User]`

Sends a date invite to the specified user. It can be accepted or refused by reacting with either a heard or broken heart, respectively. The date prompt will be randomly picked from a list of prompts (warning: can get a little wacky).

### hug
`Usage: hug [@User]`

Sends a gif containing a hug directed at a specified user.

### pat
`Usage: pat [@User]`

Sends a gif containing a pat directed at a specified user.

### pat
`Usage: pat [@User]`

Sends a gif containing a pat directed at a specified user.

### rps
`Usage: rps`

Rock Paper Scissors! Play rps against the bot. You pick your play by reacting to the bot message with a stone, paper or scissor emoji.

### slap
`Usage: slap [@User]`

Sends a gif containing a slap directed at a specified user.


## Technical
A set of commands that display helpful or technical information about the bot.

### apple
`Usage: apple`

Responds with a prompt prompting the user to react with an apple emoji. Used for testing the Emoji-Reaction code.

### changelog
`Usage: changelog [string] ; changelog`

Displays the changelog of a specific bot version. If none is provided the bot will display the current version's changelog.

### help
`Usage: help`

Provides a message with all commands and a short description about their actions.

### info
`Usage: info`

Displays some general bot information, as well as some links (Discord invite Link and GitHub Repository Link).

### neofetch
`Usage: neofetch`

Executes the 'neofetch' command on the hosting system and returns it as a message (warning: massive nerd stuff).