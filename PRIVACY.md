# Dolist and your data

**Short:** Dolist has no account, sends no usage data and does not send your cards to the internet by itself.

## What is stored, and where

All of it is in `%LOCALAPPDATA%\focus-app` on your computer (or in the folder you set in `FOCUS_HOME`):

- your cards, steps, reminders, boards, looks and their history, in a database file, with older copies made before an
  update of the database
- where the windows stand, and a few switches
- `backups`: the copies and text lists of your cards (made by the program or when you ask)
- `webview`: the working files of the web view that draws the page

These files are not encrypted by Dolist. Who can use your Windows account can read them.

## What else Dolist reads or writes

- **Clipboard:** read only when you ask for it (new thought with copied text, or pasting).
- **Computer gadget:** reads processor, memory, battery and free disk space, on this computer only.
- **AI numbers:** off until you press "Show numbers". Then it reads only the usage numbers, on this computer: from the
  end of the newest Codex session file, and from the numbers that the status line of Claude Code keeps.
- **Start with Windows:** if you switch it on, one value in your own part of the registry.
- **Connect your AI:** if you press it, Dolist adds one entry to the settings file of that AI program and keeps a copy
  of the file as it was beside it.

## Your AI

Dolist itself sends nothing. An AI program that you connect can read and change your cards through `cards.exe`. What
it reads can be sent to the provider of that AI, under that provider's terms. Connect only an AI you trust with your
cards. Text you copy and paste into an AI yourself goes where you paste it.

## Microsoft WebView2

The page is drawn by Microsoft Edge WebView2, a part made by Microsoft with its own terms and privacy statement
(<https://privacy.microsoft.com>). Dolist asks it to switch off background networking, component updates and
SmartScreen for its page. What the WebView2 Runtime itself, or Windows, sends to Microsoft is decided by Microsoft
and your Windows settings, not by Dolist.

## Removing

Uninstalling removes the program. Your cards stay in the folder above until you delete it yourself.
