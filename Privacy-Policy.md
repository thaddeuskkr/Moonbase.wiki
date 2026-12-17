# Moonbase Privacy Policy

Last updated December 17, 2026

This policy covers the Moonbase Discord app and its Minecraft chat bridge. The team running Moonbase for your community controls which features and channels are enabled. Separate Minecraft server features, such as playtime tracking and saved locations, fall outside this policy.

## What Moonbase receives and shares

- **Discord chat.** When Discord-to-Minecraft chat is enabled, Discord may send the bot messages from channels it can access. Moonbase checks the server, channel and sender type. It forwards only human chat from configured channels, showing your Discord username and message text to players with permission on the linked Minecraft servers. It does not relay direct messages, attachments, bot posts, webhook posts or system messages.
- **Discord commands.** Moonbase receives your Discord account and server identifiers, command name, options and member information. It checks role IDs when a command is restricted. The `/list` command sends only the requester a private reply with visible Minecraft player names and counts by server. It excludes vanished players.
- **Minecraft chat and activity.** Depending on server settings, Moonbase sends public chat, broadcasts and join or leave notices to Discord through webhooks. Posts may include a player name, server, channel and message. Everyone who can view the Discord channel can read these posts, including forwarded local chat. The bridge excludes private messages, group chat and mail.
- **Player avatars.** Discord may fetch a player image from [MCHeads](https://mc-heads.net/) or another image service chosen by the operator. The image URL may reveal your Minecraft account identifier (UUID) to Discord and the image service. Offline-mode players use a fallback image.

## How long data stays

The bridge processes messages and commands in memory and does not keep its own chat archive or command history. Outgoing posts stay in memory until sent or dropped. The operator keeps server, channel and role IDs in the configuration until they are changed or removed.

**Editing or deleting a message does not update copies already delivered.** Discord posts remain until deleted or removed under Discord's policies. Minecraft clients, server logs and recipients may keep separate copies. The operator cannot erase copies outside its control. See [Discord's Privacy Policy](https://discord.com/privacy) for how Discord handles data.

## Your choices and requests

To avoid relaying your messages, use unlinked channels. A moderator can tell you which channels are linked. You can also ask an administrator to remove a forwarded post.

To request access, correction or deletion of your data, privately contact an administrator of the Discord server where you use Moonbase and ask for the Moonbase operator. Include your Discord user ID or Minecraft username and, if relevant, a message link or the channel and approximate time. Never send passwords or tokens.

The operator may verify your identity before acting on a request and will delete data under its control on request unless retention is required by law. You can use the same private contact for privacy questions or concerns.

The operator will post changes to this policy here and update the date above.
