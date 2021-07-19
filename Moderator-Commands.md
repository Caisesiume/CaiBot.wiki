## <img src="https://static-cdn.jtvnw.net/badges/v1/3267646d-33f0-4b17-b3df-f923a41db1d0/1" width="22px" height="22px" /> Commands for Channel Moderators 

### Quicklinks

* [Chat Nuke](https://github.com/Caisesiume/CaiBot/wiki/Moderator-Commands#Chat-Nuke)

* [Moderation filters](https://github.com/Caisesiume/CaiBot/wiki/Moderator-Commands#Moderation-Filters)

* [Channel Points](https://github.com/Caisesiume/CaiBot/wiki/Moderator-Commands#Channel-points)

## Chat Nuke

### Use case: 

The nuke command is intended to be used by moderators to easily fight unwanted spam in the chat. 

The spam could be bots or just manual spam from users that moderators deem should be removed.

***

### `!nuke <something> <punishment> <duration>`

Any moderator can use this command.

``something`` - a word/phrase that should be deleted from chat, can be a couple of connected words in bigger spam messages (max 50 characters). 

``punishment`` - if ban, type **ban** otherwise type **amount of seconds** for a timeout.

``duration``- for how long time this word/phrase will be blacklisted in chat (in seconds). 

***

### Examples:

***

```!nuke testing ban 300``` 

Nukes the word `testing` 

A user who typed something **including the word** "testing" recently **or** types "testing" within 300s(5min) gets banned.

***

```!nuke testing this 600 300```

Nukes the phrase `testing this` 

A user who typed something **including the phrase** "testing this" recently **or** within 300s(5min) gets a 600s timeout (10min).

***

## Moderation filters

These commands can be used to modify the default settings of a filter.

Find all `<filtername>` and all default settings on [<u>this page</u>](https://github.com/Caisesiume/CaiBot/wiki/Moderation-Filters#Filters)

>Turn a filter on/off in a channel (true = enabled):
>
>`!editfilter <filtername> enabled <true/false>`

>Make the filter ban the user (true = will ban user)
>
>`!editfilter <filtername> ban <true/false>`

>Set the length of the timeout (max 1 209 600s):
>
>`!editfilter <filtername> timeout <number>`

## Channel points

**Timeout rewards** - Using this type of reward you allow chatters to timeout each other out using channel points.

**Ban rewards** - Using this type of reward you allow chatters to ban each other using channel points.

Both of the rewards require [**this**](https://github.com/Caisesiume/CaiBot/wiki/Channel-Point-Rewards#how-the-reward-timeout-works) type of input when redeeming.

<img src="https://i.imgur.com/53qDyxp.png" width="400"/>

Read more about how to use it [**here.**](https://github.com/Caisesiume/CaiBot/wiki/Channel-Point-Rewards#how-the-reward-timeout-works)


**The following commands can only be used by either the broadcaster or a moderator**

**Use the commands when redeeming the reward like the image below**

<img src="https://i.imgur.com/2sNIN1m.png" width="400" />

### New rewards
>``!add reward timeout600``  
>
>Adds a new timeout reward to the bot. timeout600 = timeout for 600s (10 min). 
>
>_Notice that there is no space between "timeout" and the number_

> ``!add reward ban``  
>
>Adds a new reward to the bot. 

### Change an already existing reward
>``!edit reward ban`` 
>
>Changes your reward into a ban reward. 


>``!edit reward timeout300`` 
>
>Changes your reward into a 5min timeout reward. 
>
>_Notice that there is no space between "timeout" and the number_