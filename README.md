# TwitchIRCDing

A small Java desktop app that plays a sound every time a new message arrives in a Twitch channel's chat. It connects to Twitch chat over IRC and runs from the system tray, so a streamer can hear new messages without keeping the chat window open.

## Features

- Connects to Twitch chat over IRC with [PircBotX](https://github.com/pircbotx/pircbotx).
- Plays a notification sound for each new chat message (messages from Nightbot are ignored).
- Lets you pick the sound from the `.wav` files in the `sounds/` folder, with a test button.
- Can be switched on and off with the **Enable Ding on Message** checkbox.
- Minimizes to the system tray (right-click the tray icon for **Open** and **Exit**).
- Prints each message, with date and time, to the console.

## Requirements

- Java (JDK 8 or later)
- Apache Ant, or NetBeans, to build. The libraries are in `lib/`.

## Configuration

Create a `twitch.properties` file in the project folder. It is listed in `.gitignore`, so your token stays out of the repository.

```properties
twitch.server.url=irc.chat.twitch.tv
twitch.server.port=6667
twitch.caphandler=twitch.tv/membership
twitch.name=your_twitch_username
twitch.oauth=your_oauth_token
twitch.channel=channel_to_watch
```

Write `twitch.oauth` without the `oauth:` prefix: the app adds it. Write `twitch.channel` without the `#`.

## Build and run

```sh
ant jar
java -jar dist/TwitchIRCDing.jar
```

Run it from the project folder, because the app reads `twitch.properties`, the `sounds/` folder and `trayicon.png` from the current directory.

## License

MIT. See [LICENSE](LICENSE).
