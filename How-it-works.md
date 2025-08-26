# Online authentication
Online authentication - request services to get player's UUID (unique id) or online properties, player can get disconnected if something fails, unless response handlers are specified in the service's configuration.

## Configuration


| JSON path                                              | Description                                                                                        | required |
|--------------------------------------------------------|----------------------------------------------------------------------------------------------------|----------|
| enabled                                                | Should online authentication be enabled                                                            | FALSE    |
| use-service                                            | Which service to use                                                                               | FALSE    |
| fallback-services[0]                                   | Which services to use next (in order) if above one fails                                           | FALSE    |
| fallback-service-remember-time                         | For how much time should last used successful service be remembered                                | FALSE    |
| max-timeout                                            | Max timeout for all requests summed up                                                             | FALSE    |
| min-timeout                                            | Min timeout for a single request                                                                   | FALSE    |
| check-for-online-uuid                                  | Check if player connects with online UUID (skips service requests)                                 | FALSE    |
| send-messages-to-console                               | Send plugin messages to console (e.g. successfully fetched)                                        | FALSE    |
| send-error-messages-to-console                         | Send plugin error messages                                                                         | FALSE    |
| service-connection-throttle                            | Connection throttle                                                                                | FALSE    |
| service-connection-throttled-message                   | Connection throttled message                                                                       | FALSE    |
| caching.enabled                                        | Should fetched player data                                                                         | FALSE    |
| caching.keep-time                                      | How much time should cache be kept                                                                 | FALSE    |
| username-changes.check-depending-on-ip-address         | ?                                                                                                  | FALSE    |
| username-changes.check-player-cache                    | ?                                                                                                  | FALSE    |
| service-defaults                                       | Everything that is defined here will be copied over all services (unless they override that value) | FALSE    |
| service-defaults.expect-status-code                    | Expected service's returned status code                                                            | FALSE    |
| service-defaults.bad-uuid-disconnect-message           | Bad UUID disconnect message                                                                        | FALSE    |
| service-defaults.default-disconnect-message            | Default disconnect message                                                                         | FALSE    |
| service-defaults.connection-error-disconnect-message   | Service connection error disconnect message                                                        | FALSE    |
| service-defaults.service-bad-status-disconnect-message | Service returned unexpected status code disconnect message                                         | FALSE    |
| service-defaults.unknown-error-disconnect-message      | Unknown (internal) error disconnect message                                                        | FALSE    |
| service-defaults.service-timeout-disconnect-message    | Service timeout disconnect message                                                                 | FALSE    |
| service-defaults.timeout                               | Timeout for service request                                                                        | FALSE    |
| service-defaults.debug                                 | Show debug messages                                                                                | FALSE    |
| service-defaults.allow-caching                         | Should fetched player data be cached                                                               | FALSE    |
| service-defaults.use-fallbacks[0]                      | When to use fallbacks                                                                              | FALSE    |
| service-defaults.headers                               | Headers to send (map)                                                                              | FALSE    |
| service-defaults.query-data                            | Query parameters to apply before request (map)                                                     | FALSE    |
| service-defaults.post-data                             | Post parameters to apply before request (map)                                                      | FALSE    |