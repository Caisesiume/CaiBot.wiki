## Modify filters

You can change the default settings to your own preferences using following commands.

> `!editfilter <filtername> enabled <true/false>`
>
> `!editfilter <filtername> ban <true/false>`
>
> `!editfilter <filtername> timeout <number>`

_Note: the `<filtername>` is the name they appear under on this page_

***

## Filters

###  Ascii 

This filter will automatically time out people sending messages considered Ascii art. 

*Default settings:*

`enabled` Yes

`ban` No

`timeout` 6s

***

### FWord


This filter handles messages including the F-word slur.

*Default settings:*

`enabled` Yes

`ban` No

`timeout` 86400 (24H)

***

### NWord


This filter handles messages including the N-word slur.

*Default settings:*

`enabled` Yes

`ban` Yes

`timeout`0

***

### Selfpromo

_(New settings to allow/not allow subs to post coming soon)_

This filter handles self-plug comments where a link to the sending user's twitch page is included. 

*Default settings:*

`enabled` Yes

`ban` No

`timeout` 600s (10 min)

***

### Spambot


This filter handles messages from bots promoting follow/view botting etc.

*Default settings:*

`enabled` Yes

`ban` Yes

`timeout` 0