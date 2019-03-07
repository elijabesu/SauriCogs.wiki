<h2>Application</h2>

Simple application cog with a 'Staff Applicant' role. 

<h3>How it works</h3>

User writes `[p]apply` and the bot DMs them (unless they have closed DMs, in that case, bot sends a notice about it into the current channel) ask asks them questions. Once the questionnaire has been finished, the bot gives them a 'Staff Applicant' role and sends an embed message with answers into appropriate channel.

Currently it does not support custom questions.

Current questions are:
- What position are you applying for?
- What is your name?
- How old are you?
- What timezone are you in? (Google is your friend.)
- How many days per week can you be active?
- How many hours per day can you be active?
- Do you have any previous experience? If so, please describe.
- Why do you want to be a member of our staff?

Example of application embed:

![application](https://i.imgur.com/NHOceSp.png)

<h3>Setting up</h3>

Run `[p]applysetup`. The bot checks if required channels and roles are already present, if not, it will create them. It will also ask you if you want your 'applications' channel to be visible to everyone. Once it is done, it will ask you to move the new channel into desired category.

<h3>Usage</h3>

Once the cog is properly set up (`[p]applysetup` has been finished), users may start using `[p]apply`, which is described in How it works section above.

<h4>Accept/Deny</h4>
To accept someone's application, use `[p]accept <target>`, where target can be a user ID, user mention or user name. The bot then checks if the user applied (and has the 'Staff Applicant' role), if so, it then asks you what role you want to accept the user as. *It only allows one role.* Once it's done, the bot DMs the user about being accepted.

To deny someone's application, user `[p]deny <target>`, where target can be a user ID, user mention or user name. The bot then checks if the user applied (and has the 'Staff Applicant' role), if so, it asks you if you'd like to specify a reason, if so, it asks for the reason. Once it's done, the bot DMs the user about being rejected (with a reason, if it has been specified).