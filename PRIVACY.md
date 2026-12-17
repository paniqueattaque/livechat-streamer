# LiveChat for Root: Privacy Policy

_Last updated: December 17, 2026_

LiveChat is a Root bot that shows messages, images, videos and sounds sent in a Root channel on a streamer's OBS overlay. This policy explains what data the bot handles, where it goes, and how long it is kept.

## Who is responsible

- **The bot** runs on Root's platform and is published by the LiveChat developer (contact below).
- **The overlay server** is not run by the developer. Each streamer runs their own LiveChat server on their own computer and connects it to the bot in their community's bot settings. The streamer is responsible for the data that reaches their server.

## What the bot handles

The bot only reads messages in the channels a community administrator selects in the bot settings, and only acts on messages that start with a LiveChat command (such as `!msg`, `!hmsg` or `!avatar`). Other messages are ignored.

When a member uses a command, the bot handles:

- **The member's Root user id and display name**, to show the name on the overlay and to find their chosen profile picture.
- **The content of the command**: the text, and any attached file or media link.
- **Media files**: the bot downloads attached files (or files from a link given in the command) and forwards them to the streamer's server. Links to private or local network addresses are refused.
- **The member's language choice** (`!lang`), stored in the bot's storage on Root so replies come in that language.
- **A short cooldown timer** per member, kept in memory only, to limit spam.

## Where the data goes

The bot sends the name, user id, text and media of a command **only to the overlay server address the community configured**, that is, the streamer's own server. It is not sent to the developer or to any other third party.

On the streamer's server:

- **Text and media** are kept **in memory only** and deleted after at most **30 minutes** (normally right after they have been shown). They are not written to disk.
- **Profile pictures** set with `!avatar` are stored on the streamer's computer until the member removes them with `!avatar off`. They are indexed by a one-way hash of the member's Root user id. The user id itself is not stored with the picture and is never sent to the overlay page.
- The overlay page in OBS only loads media from the streamer's own server, so the sites a member links to never see the streamer's IP address.

The streamer's server may be reached through a tunnel provider chosen by the streamer (for example Cloudflare or ngrok), which transports the data over HTTPS.

## What is not collected

- No analytics, advertising or tracking.
- No message content is logged by the bot. Technical logs (visible to the developer in the Root Developer Portal) contain only events such as "command received", file types and sizes, never message text, links, names or keys.
- Nothing is sold or shared for marketing.

## How long data is kept

| Data | Where | Kept for |
|---|---|---|
| Text and media of a command | Streamer's server, memory | 30 minutes at most |
| Profile picture (`!avatar`) | Streamer's computer | Until removed with `!avatar off` |
| Language choice (`!lang`) | Bot storage on Root | Until the bot is removed from the community |
| Cooldown timer | Bot memory | A few minutes |

## Your choices

- Don't use the LiveChat commands if you don't want your content shown on stream.
- Use `!avatar off` to delete your profile picture.
- Use `!hmsg` instead of `!msg` to have your command message deleted from the channel.
- Community administrators can remove the bot at any time. Streamers can delete their server folder at any time, which deletes all profile pictures it holds.

## Children

LiveChat is meant for Root communities and follows Root's own age requirements.

## Changes

If this policy changes, the date at the top is updated.

## Contact

Questions about this policy: livechat.rootbot@gmail.com
