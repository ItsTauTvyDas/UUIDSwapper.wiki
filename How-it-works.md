# Online authentication
Online authentication - request services to get player's UUID (unique id) or online properties, player can get disconnected if something fails, unless response handlers are specified in the service's configuration.

## Configuration


| JSON path                                              | Description                                                                                        |
|--------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| enabled                                                | Should online authentication be enabled                                                            |
| use-service                                            | Which service to use                                                                               |
| fallback-services                                      | Which services to use next (in order) if above one fails                                           |
| fallback-service-remember-time                         | For how much time should last used successful service be remembered                                |
| max-timeout                                            | Max timeout for all requests summed up                                                             |
| min-timeout                                            | Min timeout for a single request                                                                   |
| check-for-online-uuid                                  | Check if player connects with online UUID (skips service requests)                                 |
| send-messages-to-console                               | Send plugin messages to console (e.g. successfully fetched)                                        |
| send-error-messages-to-console                         | Send plugin error messages                                                                         |
| service-connection-throttle                            | Connection throttle                                                                                |
| service-connection-throttled-message                   | Connection throttled message                                                                       |
| caching.enabled                                        | Should fetched player data                                                                         |
| caching.keep-time                                      | How much time should cache be kept                                                                 |
| username-changes.check-depending-on-ip-address         | ?                                                                                                  |
| username-changes.check-player-cache                    | ?                                                                                                  |
| service-defaults                                       | Everything that is defined here will be copied over all services (unless they override that value) |
| service-defaults.expect-status-code                    | Expected service's returned status code                                                            |
| service-defaults.default-disconnect-message            | Default disconnect message                                                                         |
| service-defaults.bad-uuid-disconnect-message           | Bad UUID disconnect message                                                                        |
| service-defaults.connection-error-disconnect-message   | Service connection error disconnect message                                                        |
| service-defaults.service-bad-status-disconnect-message | Service returned unexpected status code disconnect message                                         |
| service-defaults.unknown-error-disconnect-message      | Unknown (internal) error disconnect message                                                        |
| service-defaults.service-timeout-disconnect-message    | Service timeout disconnect message                                                                 |
| service-defaults.timeout                               | Timeout for service request                                                                        |
| service-defaults.debug                                 | Show debug messages                                                                                |
| service-defaults.allow-caching                         | Should fetched player data be cached                                                               |
| service-defaults.use-fallbacks[0]                      | When to use fallbacks                                                                              |
| service-defaults.headers                               | Headers to send (map)                                                                              |
| service-defaults.query-data                            | Query parameters to apply before request (map)                                                     |
| service-defaults.post-data                             | Post parameters to apply before request (map)                                                      |