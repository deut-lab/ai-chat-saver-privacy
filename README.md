# AI-Chat Saver — Privacy policy

Last updated: 13 December 2026. Applies to version 2.0.54 and later.

## What the extension does

AI-Chat Saver keeps a personal library of your conversations with AI assistants (ChatGPT, Gemini, Claude, Grok, Google AI Mode) on your own computer. Built from that library, it can also keep a daily diary, a short list of next tasks (the "motivator") and put these tasks into your own Google Calendar.

## What it reads

Chats you save or allow it to collect from the AI sites you are signed in to: titles, addresses, messages, links, images and times. If you turn them on: open WhatsApp Web chats; Telegram chats through your own Telegram login; Claude Code and Codex session files and git commit logs on your computer; a daily list of new or moved project folders on your computer; events of your primary Google Calendar. Chat content may include personal information that you or other people wrote.

## Where it keeps data

In the extension's storage in your browser and, if you install the optional helper program, in the folder `%USERPROFILE%\.ai-saver` on your computer. The helper talks to the extension only on your own computer (address 127.0.0.1).

## What leaves your computer, and only when you turn it on

- **Google Drive and Sheets in your own Google account** (scope `drive.file`): a copy of the library, a summary table and the motivator files in the folder "Мотиватор" — the instruction as `CLAUDE.md`, `GEMINI.md`, `AGENTS.md` and the task list as a Markdown file. Access is limited to files this extension creates.
- **Google Calendar in your own Google account** (scope `calendar.events`), only after you connect it in the settings: the extension reads your calendar, adds the tasks you named in a motivator talk and changes your own events when you ask it to. It does not touch other calendars.
- **On the Google Calendar page** (calendar.google.com) the extension adds its own buttons and views for your own events. They act only when you press them, and you can turn them off in the settings. Marks, colors and their names are kept in the extension's Chrome storage; Chrome may sync part of it between your computers through your own Google account if Chrome sync is on.
- **Google Gemini API with your own key**: chat titles and summaries for grouping and summaries.
- **Telegram with your own bot**: the diary entry and the morning task message are sent to your own chat.
- **Claude Code on your computer, under your own subscription**: the day's facts for the diary text.
- To include images and styles in saved HTML, the extension may request them from their original sites, which may use your sign-in with those sites.

The developer has no server and does not collect, receive or store your chats, diary, tasks, calendar events, keys or any other data. There are no ads, analytics or tracking. Keys you enter (Gemini key, Telegram bot token) are stored only on your device and sent only to the service they belong to. Google sign-in is handled by Chrome; Google tokens are not written to exported files.

## Google user data

AI-Chat Saver's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Google Drive and Google Calendar data is used only to provide the features described above to you, is not transferred to anyone else, is not used for advertising, and is not read by humans. It is not used to develop, improve or train generalized AI or machine learning models.

## Your control

Every source and every transfer above is off until you turn it on in the settings, and you can turn it off at any time. You can delete chats, export the library to a file, remove the helper with one checkbox, and remove the extension. Removing the extension deletes its browser storage; files you saved, your Google Drive files and your calendar events stay until you delete them. You can revoke Google access at any time in your Google Account under Security, "Third-party apps with account access".

Copied text is subject to your operating system's clipboard settings, including history and sync, if enabled.

## Changes and contact

This policy will be updated with a new date if data use changes.
Privacy questions: deutcode@gmail.com.
