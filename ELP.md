## Error messages

### Null Preference Exception

![NullRefrenceException](https://i.imgur.com/QvzJ14D.png)

Applies to all Releases prior to v.0.4.0 beta.

Twitch disconnected you because your account was sending too many messages. Increase the cooldown between messages to be able to write while the tool is performing an action. --> See [Cooldown between Messages](https://github.com/SFFan123/MassBanTool/wiki/Cooldown-between-Messages)


***

### Crash on Dialog closing

Applies to all Releases prior to v.0.4.0 beta.

The Dialog asking for "Open File from URL" excepts a valid URL and the app will currently crash if the URL is not valid. Even if you hit abort or the X.

***

### Closing on console closing
Applies to all Releases prior to v.0.4.0 beta.

The console is bound to the process if you close it with the x windows will terminate the process and the tool closes, close the console with the button hide console. (the same button that brought the console up)

***

### Can't use buttons / enter a ban reason.
![Listtype Mixed](https://i.imgur.com/cFC1RcJ.png)

Check the list type (over the Tabpanel) if it shows Mixed the list is either a mix of Readfile and a user list or has at least one malformed entry in it. Next version of the Tool will differentiate between Mixed and Malformed and if the Logwindow is open while importing will print the row and the text that triggered the Listtype. 