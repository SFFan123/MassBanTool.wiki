Although the [Rate Limit of Twitch for mods](https://dev.twitch.tv/docs/irc/guide#rate-limits) is hard coded in the twitch client it only applies to the MassBanTool.

The minimum cooldown of 301 ms between messages is border lining to the rate limit of Twitch for mods. If you write messages in chat with the same account and exceed the tiny headroom there twitch will disconnect the clients or will put a global Timeout on your account/IP.

* 301 -> Max Speed, you should not write with the same account in any chat.
* 400-600 -> You can write some message / perform some chat actions in a chat where you have moderation privileges or VIP.
* 1400-1500 -> You can write some messages in chats where you are a normal user (sub etc. is irrelevant here).

Increasing the cooldown affects the Time needed to run through the list.

To Change the cooldown enter the cooldown in the cooldown number field. (min of that field is 301, and it does steps of 10).

To apply the cooldown you need to click apply.

![cooldown setting](https://i.imgur.com/1Bo2sSQ.png)