# Apple Reminders for Claude Desktop

A local extension that lets Claude Desktop read and write your macOS Reminders, the same shape of thing as the built-in Apple Notes extension. It runs entirely on your Mac and talks to Reminders through AppleScript. Nothing leaves your computer.

## Install

Pick any one of these:

- Double-click `apple-reminders.mcpb`
- Or drag it into the Claude Desktop window
- Or Settings > Extensions > Advanced settings > Install Extension, then select the file

Claude Desktop reads the manifest, shows an install dialog, and adds it. It should appear in your Local MCP servers list next to Apple Notes.

## Grant permission (first use)

The first time Claude touches Reminders, macOS pops a permission prompt. Click Allow.

If it gets blocked instead of prompting:

- System Settings > Privacy & Security > Automation, find Claude (or Claude Desktop), and turn on Reminders
- If it still fails, also check System Settings > Privacy & Security > Reminders

Then try again.

## Try it

- "What are my reminder lists?"
- "What's on my Fitness list?"
- "Add 'Buy chicken' to my Fitness list due July 10 at 5pm"
- "Mark the supplements reminder complete"

## Tools it adds

- list_reminder_lists
- list_reminders (scope to a list, include completed, or filter by text)
- create_reminder (title, list, notes, due date, priority)
- update_reminder (title, notes, due date, clear due date, completion)
- complete_reminder

Due dates use a plain format like `2026-07-10` or `2026-07-10 17:00` in local time. A date with no time defaults to 9:00 AM.

## Good to know

- Same Apple limitation as every third-party Reminders integration, including Claude on iPhone: it can't touch newer features like tags and subtasks, since Apple doesn't expose them to outside apps.
- It's your own local code. You can rename the `.mcpb` to `.zip` and unzip it to read every line before trusting it.
- macOS only. Your iPhone keeps using its built-in native integration as before, no change there.
