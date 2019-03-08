Lock `@everyone` from sending messages.

<h2>How it works</h2>

Moderator writes `[p]lock` which causes the bot to overwrite the current channel's permissions so that only Moderators can type in the channel.

![lock](https://i.imgur.com/xtv9yIh.jpg)

Moderator writes `[p]lockserver` which causes the bot to overwrite all channels' (except those set to be ignored) permissions so that only Moderators can type in them.

![lockserver](https://i.imgur.com/emAseb9.jpg)

<h2>Setting up</h2>

Run `[p]setlock`. The bot asks you two simple questions.

You may add channels into an ignored list by running `[p]lockignore <channel>` and remove them by running `[p]lockunignore <channel>`. This will ensure that during server (un)lockdown, these channels will be kept the same without any change. Use this for channels like announcements.

If you DON'T use roles to access certain channels, skip to 'Usage'.

If you DO use roles to access certain channels, your channel permissions need to be set a certain way for this cog to work.

Firstly, `@everyone`'s permissions should be set like this:

![everyone](https://i.imgur.com/fOeCA9n.jpg)

Secondly, the role(s)'s permissions should be set like this:

![role](https://i.imgur.com/pS8wPpI.jpg)

**If you do not have the permissions set like this, `[p]lock` and `[p]lockserver` will not work!**

<h2>Usage</h2>

Mods may lock the channel, so that only they can type, by running `[p]lock`. And letting everyone be able to type in the channel again, by running `[p]unlock`.

If they wish to lock the entire server, they may use `[p]lockserver`. This will overwrite *ALL* server's channels' permissions. To unlock the server, type `[p]unlockserver`.

<h2>Warning</h2>

Please, set the ignored channels correctly! You don't want regular users to be able to type in important channels, such as announcements, rules, etc.