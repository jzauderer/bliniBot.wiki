## General Commands

Command | Description | Usage
--- | --- | ---
!blini [optional number] | Sends a random cat image. If given a number, it will send that specific cat image from a list. The filename of each image contains which number it is | '!blini' : sends a random image   '!blini 5' : sends the 5th cat image in the list
!phrase [optional word] | Sends a random message based on what this bot hears. The bot gathers data on what words are said and what words follow those in servers its in and stores them, and calling this command makes the bot send a message based on that data. If given a parameter, it will attempt to create a sentence starting with the given word. | '!phrase' : Sends a random phrase based on the data the bot has stored
!following [required word] | Sends a list of all the words that have been seen following the given word (for use with !phrase) | '!following bot' : Sends a message containing all the words that have been seen following the word 'bot' in messages

___

## Administrative Commands

Command | Description | Usage
--- | --- | ---
!purge [required number] | Deletes the last x messages in the channel, where x is the given number. Can purge at most 99 messages at once | '!purge 10' : Deletes the last 10 messages posted in the channel. Also deletes the message in which the command is given, but that does not count as one of the 10.