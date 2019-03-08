An advanced version of [Lock](https://github.com/elijabesu/SauriCogs/wiki/Lock). You're required to read this Wiki page as I do not take any responsibility in it breaking your server.

<h2>How it works</h2>

Absolutely the same as [Lock](https://github.com/elijabesu/SauriCogs/wiki/Lock) but with way more options and variables.

<h2>Setting up</h2>

Run `[p]setlock` which will give you a menu of subcommands. You may not have to use them all (and some will not even let you), that's why you should start with running `[p]setlock setup`. The bot will then ask you a few basic questions (depending on your answers, it could be two, it could be more). 

Once you are done and content with your settings, use `[p]setlock toggle` to enable/disable the cog.

<h3>Ignored channels</h3>

Same as with [Lock](https://github.com/elijabesu/SauriCogs/wiki/Lock), you may add channels into an ignored list by running `[p]setlock ignore <channel>` and remove them by running `[p]setlock unignore <channel>`. This will ensure that during server (un)lockdown, these channels will be kept the same without any change. Use this for channels like announcements.

<h3>Initial setup</h3>

Now, all the next settings depend on your answers as there's multiple scenarios. So let me go through the questions and let's number our scenarios.

Q1: *Do you use roles to access channels? (yes/no)*

Q2: *Do you have different channels that different roles can access? (yes/no)*

Q3: *You answered no but you answered yes to `Do you use roles to access channels?` What roles can access your channels?*

Q4: *Would you like to add default value for when a channel isn't specified? (yes/no)*

Q5: *What are the default roles that can access your channels? (Must be **comma separated**)*

Q6: *Okay, `{0}lock` will give an error and will not lock a channel if the channel hasn't been added.*

Q7: *What is your Moderator role?*

|ID|Q1|Q2|Q3|Q4|Q5|Q6|Q7|
|---|---|---|---|---|---|---|---|
|1|no|doesn't ask|doesn't ask|doesn't ask|doesn't ask|doesn't ask|Mod role|
|2|yes|no|Role1, Role2|doesn't ask|doesn't ask|doesn't ask|Mod role|
|3|yes|yes|doesn't ask|no|doesn't ask|doesn't ask|Mod role|
|4|yes|yes|doesn't ask|yes|Role1, Role2|doesn't ask|Mod role|

These answers will result in the following settings:

|ID|everyone|special|roles|default|default roles|channels|moderator|
|---|---|---|---|---|---|---|---|
|1|TRUE|FALSE|NULL|FALSE|NULL|{}|Mod role|
|2|FALSE|FALSE|Role1, Role2|FALSE|NULL|{}|Mod role|
|3|FALSE|TRUE|NULL|FALSE|NULL|is needed|Mod role|
|4|FALSE|TRUE|NULL|TRUE|Role1, Role2|is needed|Mod role|

<h3>Special channels</h3>

If scenario with ID 3 or 4 is your scenario, you are required to add channels into the list and give them their permissions.

Run `[p]setlock add <channel>` to add the specified channel into the list. The bot then asks you what role can access the channel and saves those permissions.

You can remove the channels' permissions with `[p]setlock remove <channel>`.

<h3>Settings display</h3>

You can display your settings by running `[p]setlock settings`. This will fetch all settings for the current server.  

<h4>Settings after initial setup*:</h4>

![initial](https://i.imgur.com/X2AyNnn.png)

<h4>Settings after fully setting everything*:</h4>

![advancedlock](https://i.imgur.com/nEFU0qq.png)

*My server's scenario is no. 3 btw.

<h3>Settings reset</h3>

You may reset all settings to their default value by running `[p]setlock reset`. This needs your confirmation, as **this action cannot be undone** and you will have to go through the entire setup all over again!

<h2>Usage</h2>

Mods may lock the channel, so that only they can type, by running `[p]lock`. And letting everyone be able to type in the channel again, by running `[p]unlock`.

If they wish to lock the entire server, they may use `[p]lockserver`. This will overwrite *ALL* server's channels' permissions. To unlock the server, type `[p]unlockserver`.

<h2>Warning</h2>

***This cog can be extremely dangerous if setup/used incorrectly.*** Use at your own risk because I wrote out everything and if it still manages to break your server, I take no responsibility in it. 

*I fully support this cog as it's a masterpiece that I am very proud of.* However, it gives your Admins a LOT of power, so use it very wisely.

I tried to put in as many checks as I could, so it *should not* allow you something that would break it (if setup correctly) - it has a LOT of 'Uh oh's. However, I'm still a human and this is my biggest project so far, so it can have some flaws. It's pretty hard to properly test all possible scenarios, so yeah. Definitely open an issue if you find something that could be handled better.