The same jar can be used for Velocity, BungeeCord, Paper and Folia. Forks should work too, like Purpur (Paper fork).

## Supported minimum versions
| Software    | Min. Version | Technical description on why                                                                                                                                                                                                        |
|:------------|:------------:|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Velocity    |    3.0.0     | Added EventTask for handling events asynchronously                                                                                                                                                                                  |
| Paper/Folia |    1.20.6    | Added Brigadier API                                                                                                                                                                                                                 |
| BungeeCord  |    1.12.2    | Added username variable to InitialHandler class ([5bc189f commit](https://github.com/SpigotMC/BungeeCord/commit/5bc189fbb7e8ca19984544af78a083024404fb2a#diff-31cdf8a75af6241363ce37c0bd506c8b70bd4e56a5b9d1527267f5c9d0daa290R95)) |

## Limits
| Feature               | Velocity | Paper/Folia  |   BungeeCord   |
|:----------------------|:--------:|:------------:|:--------------:|
| Online authentication |    +     | Offline mode |  Offline mode  |
| Username change       |    +     |      +       |    Unstable    |
| UUID change           |    +     |      +       |    Unstable    |
| Properties change     |    +     |      +       |    Unstable    |
| Skin shows up*        |    +     |      +       | **Not tested** |

**Skin shows up** — velocity has the ability to transfer player's properties if setting `proxies.velocity.enabled` in the backend is set to `true`  

**Offline mode** — that feature will only work if the server is running in offline mode. Proxy like velocity allows
offline players to skip Mojang authentication. If that feature is enabled and server is running in offline mode, the
players will simply get default invalid session error (or if somehow it passes thought that, generic disconnect message). 

**Unstable** — plugin uses reflection to access software's internals, meaning this can break in future versions! Though
I really doubt they will change something drastically.