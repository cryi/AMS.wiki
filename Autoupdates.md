Supports 3 levels of autoupdates: 

0. `node` 
    - auto updates only node core binary through container rebuild
    - similar to manual `sh configurator --update-node`

    Examples:
    - `sh configurator --full --auto-update-level=0`
    - `sh configurator --auto-update --auto-update-level=0`
    - `sh configurator --auto-update --auto-update-level=node`

1. `service` (default) 
    - auto updates node service definition and node core binary
    - similar to manual `sh configurator --update-node --update-service`

    Examples:
    - `sh configurator --full`
    - `sh configurator --auto-update`
    - `sh configurator --auto-update --auto-update-level=1`
    - `sh configurator --auto-update --auto-update-level=service`

2. `all` (recommended for beginners)
    - auto updates AMS, node service definition and node core binary
    - similar to manual `sh configurator --update-node --update-service --update-configurator`

    Examples:
    - `sh configurator --full --auto-update-level=2`
    - `sh configurator --auto-update --auto-update-level=2`
    - `sh configurator --auto-update --auto-update-level=all`
