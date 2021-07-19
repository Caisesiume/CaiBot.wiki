Not sure how to use the nuke command? _Check [Examples](https://github.com/Caisesiume/CaiBot/wiki/Chat-Nuke#examples)_

### Use case: 

The nuke command is intended to be used by moderators to easily fight unwanted spam in the chat. 

The spam could be bots or just manual spam from users that moderators deem should be removed.

***

### `!nuke <something> <punishment> <duration>`

Any moderator can use this command.

>``something``
> 
>a word/phrase that should be deleted from chat, can be a couple of connected words in bigger spam messages (max 50 characters). 

>``punishment`` 
>
>type **ban** for the nuke to ban users.
>
>type **amount of seconds** for a timeout.

>``duration``
>
>for how long time this word/phrase will be blacklisted in chat (in seconds). 

***

### Examples:

Ban:

>```!nuke testing ban 300``` 
>
>Nukes the word `testing` 
>
>A user who typed something **including the word** "testing" recently **or** types "testing" within 300s(5min) gets banned.

Timeout:

>```!nuke testing this 600 300```
>
>Nukes the phrase `testing this` 
>
>A user who typed something **including the phrase** "testing this" recently **or** within 300s(5min) gets a 600s timeout (10min).

