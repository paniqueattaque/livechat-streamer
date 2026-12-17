# LiveChat for Root: streamer overlay

Show your viewers' messages, images, videos and sounds on your stream, live from your Root community.

## Download

**[⬇ Download LiveChat for Windows](https://github.com/paniqueattaque/livechat-streamer/releases/latest/download/LiveChat-streamer.zip)**

Windows 10 or 11. Nothing else to install.

## How it works

1. Install the **LiveChat** bot in your Root community.
2. Unzip the download and double-click **LiveChat.exe**.
   Windows may say "Windows protected your PC": click **More info**, then **Run anyway**.
3. The window shows three things:
   - the **server address** and the **API key**: paste them into the LiveChat bot settings in your Root community, and pick the channel your viewers will use;
   - the **OBS link**: in OBS, add a **Browser** source with this link (1920 × 1080).
4. In the Root channel, type `!status` to check that everything is connected.

Keep the LiveChat window open while you stream. Never show it on stream: the key and the link are secret.

The full step-by-step guide is `README-STREAMER.txt`, inside the download.

## Commands in Root

| Command | What it does |
|---|---|
| `!msg <text>` | Show a message on the stream |
| `!msg` + attached file | Show an image, a video or a sound |
| `!hmsg <text>` | Same, and your command message is deleted from the channel |
| `!avatar` + image | Set your profile picture on the overlay (`!avatar off` to remove it) |
| `!lang <code>` | Choose the bot's language |
| `!status` | Check that the overlay is reachable |
| `!skip` / `!clear` | Moderators: skip the current item / empty the queue |
| `!help` | Show all commands |

## Privacy

LiveChat runs on your own PC: your viewers' messages and media go only to your computer, and are deleted after they are shown. See the [privacy policy](PRIVACY.md).

## Contact

livechat.rootbot@gmail.com
