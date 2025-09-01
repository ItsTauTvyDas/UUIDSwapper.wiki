# Paper Configuration
This only works on paper and velocity!

| Option            | Description                                                                                 |
|-------------------|---------------------------------------------------------------------------------------------|
| use-mini-messages | Should plugin use Paper's MiniMessages (color codes with `&` won't work if this is enabled) |

# Database Configuration
Database is used for caching fetched player data.

| Option  | Description                                                                                                                                                                                                                                                                                    |
|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| enabled | Should database be enabled                                                                                                                                                                                                                                                                     |
| driver  | Which driver to use from `drivers` array                                                                                                                                                                                                                                                       |
| debug   | Should debug message to console be enabled (shows when connection was open/close etc.)                                                                                                                                                                                                         |
| drivers | Defined drivers implementations ([SQLiteImplementation](#database-driver-sqlite-implementation), [JsonImplementation](#database-driver-json-implementation), [MemoryCacheImplementation](#database-driver-memory-cache-implementation))                                                        |

# (Database Driver) SQLite Implementation
SQLite (JDBC) file-based driver to use for caching player data. The driver is not bundled with the plugin but you have the ability to automatically download it and load it.

| Option            | Description                                                                                                                                                                            |
|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name              | Name of the driver                                                                                                                                                                     |
| class             | (Do not edit unless you are implementing your own driver!!!) Driver class path to load and initiate for later use, if class is defined without a package, it's treated as built-in one |
| timeout           | Driver's connection timeout                                                                                                                                                            |
| keep-open-time    | For how much time in seconds driver's connection should be open                                                                                                                        |
| timer-repeat-time | Internal timer's update frequency in seconds for checking keep-open-time                                                                                                               |
| download-driver   | Should SQLite driver be downloaded                                                                                                                                                     |
| download-url      | Download URL to download driver from                                                                                                                                                   |
| file              | File to store SQLite database                                                                                                                                                          |
| args              | SQLite arguments                                                                                                                                                                       |

# (Database Driver) JSON Implementation
JSON file-based driver to use for caching player data.

| Option        | Description                                                                                                                                                                            |
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name          | Name of the driver                                                                                                                                                                     |
| class         | (Do not edit unless you are implementing your own driver!!!) Driver class path to load and initiate for later use, if class is defined without a package, it's treated as built-in one |
| split         | Should driver make a directory to stone each player in their own JSON file                                                                                                             |
| keep-loaded   | Should JSON be **always** loaded                                                                                                                                                       |
| beautify-json | Should JSON be saved as beautified                                                                                                                                                     |
| file-name     | File to store JSON. If `split` is enabled and no {original-uuid} is defined, the UUID will be prefixed with a dot after it                                                             |

# (Database Driver) Memory Cache Implementation
Memory-based driver to use for caching player data. No configuration needed for this.

| Option | Description                                                                                                                                                                            |
|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name   | Name of the driver                                                                                                                                                                     |
| class  | (Do not edit unless you are implementing your own driver!!!) Driver class path to load and initiate for later use, if class is defined without a package, it's treated as built-in one |

# Online Authentication Configuration
Request services to get player's UUID (unique id) or online properties, player can get disconnected if something fails, unless response handlers are specified in the service's configuration.

| Option                                                         | Description                                                                                                                         |
|----------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| enabled                                                        | Should online authentication be enabled                                                                                             |
| use-service                                                    | Which service to use                                                                                                                |
| fallback-services                                              | Which services to use next (in order) if above one fails (`array`)                                                                  |
| fallback-service-remember-time                                 | For how much time should last used successful service be remembered                                                                 |
| max-timeout                                                    | Max timeout for all requests summed up (-1 to disable)                                                                              |
| min-timeout                                                    | Min timeout for a single request (0 to disable)                                                                                     |
| check-for-online-unique-id                                     | Check if player connects with online UUID (skips service requests). This works by comparing generated offline UUID to player's UUID |
| send-messages-to-console                                       | Send plugin messages to console (e.g., when successfully fetched)                                                                   |
| send-error-messages-to-console                                 | Send plugin error messages                                                                                                          |
| service-connection-throttle                                    | How much time to wait before requesting already used service                                                                        |
| service-connection-throttled-message                           | Connection throttled disconnect message                                                                                             |
| caching                                                        | Cache configuration                                                                                                                 |
| service-defaults                                               | Everything that is defined here will be copied over all services (unless some service override that value)                          |
| [services](#service-configuration)                             | Service list (`array`)                                                                                                              |

# Service Cache Options
Fetched player data caching

| Option    | Description                            |
|-----------|----------------------------------------|
| enabled   | Should fetched data be saved           |
| keep-time | Player data expiration time in minutes |

# Default Service Options
Whatever is defined in this section is also going to be available in [service's configuration](#service-configuration).

| Option                                 | Description                                                                              |
|----------------------------------------|------------------------------------------------------------------------------------------|
| request-method                         | Request method to use (GET or POST)                                                      |
| bad-unique-id-disconnect-message       | Disconnect message when service failed to get UUID from specified JSON path              |
| default-disconnect-message             | Default disconnect message                                                               |
| connection-error-disconnect-message    | Unknown connection error disconnect message                                              |
| bad-status-disconnect-message          | Unexpected request's returned status code disconnect message                             |
| unknown-error-disconnect-message       | Internal unknown/overlooked error disconnect message                                     |
| timeout-disconnect-message             | Service timed-out disconnect message                                                     |
| rate-limited-disconnect-message        | Service rate limited disconnect message                                                  |
| properties-failed-disconnect-message   | Failed to get properties disconnect message                                              |
| max-requests-per-minute                | Max request per minute for the service                                                   |
| expect-status-code                     | Expected status code from service's endpoint                                             |
| timeout                                | Service's time-out time in milliseconds                                                  |
| allow-caching                          | Should service's fetched player data be cached?                                          |
| require-properties                     | Should properties be required (disconnect otherwise)                                     |
| custom-placeholders                    | Custom placeholders `(key -> value)` to use in disconnect messages and response handlers |
| custom-status-code-disconnect-messages | Custom disconnect messages `(key -> value)` based on returned service's status code      |
| debug                                  | Should debug messages to console be enabled                                              |
| use-fallbacks                          | On which circumstances should next (fallback) service be used                            |
| post-data                              | Post `(key -> value)` data for service's request to the endpoint                         |
| query-data                             | Query `(key -> value)` data for service's request to the endpoint                        |
| headers                                | Headers `(key -> value)` for service's request to the endpoint                           |

# Service Configuration
A service is used for fetching player's data.

| Option                                               | Description                                                                                                           |
|------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| enabled                                              | Should this service be enabled                                                                                        |
| name                                                 | Name for the service that can be used in `use-service` or `fallback-services`                                         |
| endpoint                                             | Endpoint to where request should be sent                                                                              |
| json-path-to-uuid                                    | JSON path to player's unique ID (support dashless UUIDs too), leave empty if response is suppose to be text only      |
| json-path-to-properties                              | JSON path to player's properties                                                                                      |
| request-services-for-properties                      | Which services should be used for fetching player's properties, `json-path-to-properties` is also included if defined |
| [response-handlers](#response-handler)               | Custom response handlers                                                                                              |

# Response Handler
Handle request's response - allow player to join/disconnect them, set properties required and etc., based on conditions. Response handlers are checked one by one until it finds the matching one, and executes it.

| Option                     | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| order                      | In which order should this response handler be executed (ascending)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| event                      | At what event should this response handler be executed. Available events:<br/>    `PRE_REQUEST` - action before request<br/>    `POST_REQUEST` - action after request<br/>    `FETCHED_UUID` - action when UUID was fetched<br/>    `PRE_PROPERTIES_FETCH` - action when properties are about to be fetched (and checked if they should be fetched)<br/>    `FETCHED_PROPERTIES` - action when properties were fetched<br/>    `PRE_FALLBACK_USE` - action on before any fallback use<br/>    `PLAYER_DATA_FETCHED` - last action when player's UUID and/or properties were fetched |
| allow-player-to-join       | Should the player be allowed to join (this is forceful option, meaning if it's true, no matter what, the player will be able to join, if false - instant disconnect, null - allow plugin to decide internally)                                                                                                                                                                                                                                                                                                                                                                      |
| apply-properties           | Should properties be applied for the player                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| require-properties         | Should properties be required to be requested and applied (disconnect if no properties or fallback could be used)                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| disconnect-message         | Custom disconnect message if `allow-player-to-join` is set to false                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| message-to-console         | Send custom message to console (extra debugging?)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| console-message-type       | Message type to send to console (INFO/WARNING/ERROR)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| conditions-mode            | Message type to send to console (AND / OR), default is AND                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ignore-conditions-case     | Should conditions ignore placeholder value casing                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| force-string-on-conditions | When comparing, should placeholder's value and specified value be converted to string for comparison                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| conditions                 | Conditions (placeholder -> value) to check if response handler should be executed. Note that not everything can be a text (in "" quotes), comparison is done checking if both objects are equal,<br/>or if you really want simplicity, enable above setting                                                                                                                                                                                                                                                                                                                         |

# Randomizer Configuration
Randomize player's username and UUID. This will be prioritized if online authentication is enabled (it also depends if `fetch-properties-from-services` is enabled)!

| Option                         | Description                                                                                           |
|--------------------------------|-------------------------------------------------------------------------------------------------------|
| enabled                        | Should randomizer be enabled                                                                          |
| use-properties                 | Should properties be applied (skin textures)                                                          |
| fetch-properties-from-services | Should properties first be fetched from services (doesn't matter if online authentication is disabled |
| username.randomize             | Should plugin randomize player's username                                                             |
| username.save                  | Should player's random username be remembered.                                                        |
| username.characters            | Random characters to pick from                                                                        |
| username.from-length           | Minimum length of randomized username                                                                 |
| username.to-length             | Maximum length of randomized username                                                                 |
| unique-id.randomize            | Should plugin randomize player's unique ID (UUID)                                                     |
| unique-id.save                 | Should player's random unique ID be remembered                                                        |

# Swapped Unique IDs Configuration
Swap player's unique id/username to another unique id.

| Option  | Description                                            |
|---------|--------------------------------------------------------|
| enabled | Should player unique id swapping be enabled            |
| swap    | A map `(uuid/username -> uuid)` for swapped unique ids |

# Swapped Player Names Configuration
Swap player's UUID/username to a new username.

| Option  | Description                                                |
|---------|------------------------------------------------------------|
| enabled | Should player username swapping be enabled                 |
| swap    | A map `(uuid/username -> username)` for swapped unique ids |

# Command Messages Configuration
Messages for command output. Placeholders available in all messages:
`{command}` - command name
`{prefix}` - prefix defined in `prefix`

| Option                        | Description                                                                                                                                                                                                             |
|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| prefix                        | Command's prefix                                                                                                                                                                                                        |
| no-arguments                  | Message when no arguments                                                                                                                                                                                               |
| reload-success                | Message when reload was successful. Available placeholders:<br/>`{took}` - how many milliseconds took to                                                                                                                |
| reload-database-driver-failed | Message when database driver failed to load. Available placeholders:<br/>`{driver}` - driver's name that failed to load                                                                                                 |
| reload-failed                 | Message when plugin failed to reload. Available placeholders:<br/>`{error.class}` - exception's full (with package) class<br/>`{error.class-name}` - exception's class name<br/>`{error.message}` - exception's message |
| player-pretend-success        | Message when player successfully pretends to be another player on next server join. Available placeholders:<br/>`{new_username}` - player's new username<br/>`{new_uuid}` - player's new unique ID                      |
| player-pretend-failed         | Message when plugin wasn't able to fake another player                                                                                                                                                                  |
| debug-header                  | Header message for debug messages                                                                                                                                                                                       |

**This file was auto-generated by an annotation processor.**