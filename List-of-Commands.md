# List of all bot commands
This is a list of all commands in LunaLoop with their respective usage.

## Chatting
General commands used for chatting.

### echo
`Usage: echo [string]`

Sends an embeded message containing the inputted string.

### echodel
Usage: echodel [string]

Works the same as echo, deletes the command message as well.

### hello
Usage: hello

Responds with a random greeting.

### profile
Usage: profile [@User]

Displays some public information about the specified user.


## Goodies
Goodies are a form of "currency" that is passively gained while chatting.

### balance
Usage: balance ; balance [@User]

Display the balance of goodies of a specified user (if none is provided, displays your own balance).

### daily
Usage: daily

Redeem your daily amount of goodies (every 24h).

### transfer
Usage: transfer [integer] [@User]

Transfer a specified amount (positive integer) to another user. You are required to own the amount you are going to transfer.


## Math

### checklove
Usage: checklove [@User] [@User]

Returns the "compatibility" of two users depending on their respective User IDs.

### checktruth
Usage: checktruth [string]

Returns a truth-value for a given string. The truth value is calculated by converting the string into base64 and doing some math on it.

### convert
Usage: convert [number] [initial unit: string] [goal unit: string] ; convert list

Converts a number from one to another unit of measurement (only works with units in the same group: temperature, length, volume, ...).

