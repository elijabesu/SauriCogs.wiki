A simple suggestion box.

<h2>How it works</h2>

User writes `[p]suggest <suggestion>` and the bot sends an embed message with the suggestion into appropriate channel, reacts to it with a tick and a cross so members can vote,and DMs the user about successful posting.

Example of suggestion embeds:

![suggestion](https://i.imgur.com/Ga8cIRM.jpg)

<h2>Setting up</h2>

Run `[p]suggestsetup`. The bot checks if required channels are already present, if not, it will create them (default permissions are everyone can see the channels but cannot send messages). Since rejected-suggestions is optional, it asks if you want it, if so, it creats it. Once it is done, it will ask you to move the new channels into desired category.

<h2>Usage</h2>

Once the cog is properly set up (`[p]suggestsetup` has been finished), users may start using `[p]suggest <suggestion>`, which is described in How it works section above.

<h3>Approve/Reject</h3>

To approve someone's suggestion, use `[p]approve <message ID>` (how to get message ID is written below). The bot will find the original posted and DM them about their suggestion being approved, repost the message into approved-suggestions channel and delete the original message in suggestions channel.

To reject someone's suggestion, use `[p]reject <message ID> [reason]` (how to get message ID is written below), where *reason* is optional. The bot will find the original posted and DM them about their suggestion being rejected, delete the original message in suggestions channel and if you have enabled rejected-suggestions channel, it will repost the message there.

<h4>Get message ID</h4>

To enable being able to get message IDs, go to your Settings in Discord, 'Appearance' tab, under Advanced enable 'Developed Mode'. Then all you need to do is click on the three dots by your desired message and click on 'Copy ID'.