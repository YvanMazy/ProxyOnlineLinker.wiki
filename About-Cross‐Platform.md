The goal of the project is to work across the various existing Minecraft server platforms.
It is therefore possible to broadcast and replace the display of online players on all supported platforms: Spigot, BungeeCord, Velocity, and TransferProxy.

## 🐛 Spigot's peculiarity

Unlike the other platforms, Spigot's API does not allow changing the number of connected players shown in the MOTD directly.
As a result, it is necessary to work at the packet level, which requires additional effort. This is planned for the future, but for now, the MOTD replacement feature is not functional on Spigot.
However, the broadcasting feature works perfectly.