# Introduction

The project has two main functions: Replacing the number of connected players displayed in the MOTD with another value and Broadcasting the number of connected players from a server.

ℹ️ By default, the configuration disables both functions to avoid unexpected issues. It’s up to you to enable the one you want to use on a server.

## 🎭 Status

This section manages the replacement of the number of connected players on a server. For example, on a BungeeCord server, you might want to display the aggregated number of players connected across several servers.
To determine the number of connected players to display, you need to configure the "sources" in the configuration. For instance, you can set up a source of type PING that sends a MOTD ping request to another server.

## 📡 Broadcasting

This section manages broadcasting the number of connected players to a target. For example, a Spigot server can broadcast its player count to a Redis server, which can then be used as a source in the "Status" section above.

---

🆘 If you have any problems or questions, feel free to [open an issue](https://github.com/YvanMazy/ProxyOnlineLinker/issues). The project is active and responses are generally quick.
