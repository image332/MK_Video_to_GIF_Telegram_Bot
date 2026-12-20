# MK VIDEO TO GIF Telegram Bot

Professional Telegram video-to-GIF bot using Pyrogram (MTProto) and FFmpeg.

## Features
- Video, animation and video-document input
- GIF conversion with FFmpeg palette optimization
- Configurable FPS, width, duration and input size
- Button-based admin panel
- Statistics, broadcast, ban/unban
- Multiple force-join channels
- Maintenance mode and custom welcome message
- SQLite database on persistent Render disk

## Important about 500 MB
This project uses Pyrogram/MTProto rather than the standard Bot API file-download endpoint, so it can handle larger Telegram media where Telegram account/API limits permit. 500 MB is a configured target, **not a guarantee**. Render disk, RAM, CPU, execution time, Telegram file availability, and the output GIF size can limit real-world use. A 500 MB input can produce a very large GIF. The bot currently refuses GIF outputs over 50 MB because normal Telegram bot media uploads have practical/API limits; shorten the clip or reduce FPS/width if that happens.

## Deploy on Render
1. Create a Telegram bot with @BotFather and copy its token.
2. Get `API_ID` and `API_HASH` from https://my.telegram.org.
3. Find your numeric Telegram user ID using the bot's `/id` command after first deploy, or a trusted ID bot.
4. Push this folder to a GitHub repository.
5. In Render, choose **New + → Blueprint** and select the repository.
6. Add these environment variables in Render:
   - `API_ID`
   - `API_HASH`
   - `BOT_TOKEN`
   - `OWNER_ID` (your numeric Telegram user ID)
7. Deploy. Keep the persistent disk enabled.

## Admin usage
Send `/admin` to open the button panel. For force-join:
- Add the bot as an administrator in each required channel.
- Tap Add force-join and send `@channelusername | Channel Name` or `-100... | Channel Name`.
- Turn Force-join ON.

Admin operations that require a value will ask you to send that value in chat.

## Commands
- `/start` — Start bot
- `/help` — Usage
- `/id` — Show your numeric Telegram ID
- `/admin` — Admin panel (admins only)

## Notes
- Render worker is a paid always-on service; free instances may sleep or be unavailable for worker workloads.
- The default converter processes up to 30 seconds. Admin can change limits from the panel.
- Do not expose your bot token, API hash, or API ID publicly.
