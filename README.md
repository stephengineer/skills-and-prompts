# Skills and prompts

My collection of reusable AI prompts and agent skills.

## Prompts

### [Daily Slack and calendar brief](prompts/daily-slack-and-calendar-brief.txt)

Turn recent Slack conversations and the next seven days of calendar events into a short morning plan. The brief highlights what to do first, who needs a reply, and which meetings need preparation. It links back to the sources and labels suggested follow-ups.

Run the prompt in an assistant with access to Slack and your calendar. To personalize it, supply a separate private note with your workweek, current priorities, and an end date for temporary goals. Keep that note outside this repository. The brief stays in the chat unless you authorize delivery elsewhere.

### [Message polishing](prompts/message-polishing-system-prompt.txt)

Polish Slack messages, emails, meeting comments, and slides in natural U.S. English while preserving your voice, technical details, and level of certainty.

Copy the full text into the system prompt field, then send a draft. By default, the reply contains only the revised message.

## Skills

**[Humanizer](https://github.com/blader/humanizer/blob/main/skills/humanizer/SKILL.md)** is the external writing skill that inspired the message polishing prompt.

## Adding to the collection

- Save standalone prompts as `prompts/<name>.txt` and local skills as `skills/<name>/SKILL.md`.
- Link each entry here with a short description and credit the source when applicable.
- Edit files in place. Open **History** on a file in GitHub to compare revisions or find an earlier version.
