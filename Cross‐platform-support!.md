The same jar can be used for Velocity, BungeeCord, Paper and Folia. Forks should work too, like Purpur (Paper close).

## Limits
| Feature               | Velocity |  Paper/Folia  |  BungeeCord   |
|:----------------------|:--------:|:-------------:|:-------------:|
| Online authentication |    +     | Offline mode* | Offline mode* |
| Username change       |    +     |       +       |   Unstable*   |
| UUID change           |    +     |       +       |   Unstable*   |
| Properties change     |    +     |       +       |   Unstable*   |

**Offline mode** — that feature will only work if the server is running in offline mode. Proxy like velocity allows offline players to skip Mojang authentication. If that feature is enabled and server is running in offline mode, the players will simply get default invalid session error (or if somehow it passes thought that, generic disconnect message).

**Unstable** — plugin uses reflection to access software's internals, meaning this can break in future versions! Though I really doubt they will change something drastically.