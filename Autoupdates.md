Supports 3 levels of autoupdates: 

0. `node` 
    - auto updates only node core binary through container rebuild
    - similar to manual `./ams --update-node`

    Examples:
    - `./ams --full --auto-update-level=0`
    - `./ams --auto-update --auto-update-level=0`
    - `./ams --auto-update --auto-update-level=node`

1. `service` (default) 
    - auto updates node service definition and node core binary
    - similar to manual `./ams --update-node --update-service`

    Examples:
    - `./ams --full`
    - `./ams --auto-update`
    - `./ams --auto-update --auto-update-level=1`
    - `./ams --auto-update --auto-update-level=service`

2. `all` (recommended for beginners)
    - auto updates AMS, node service definition and node core binary
    - similar to manual `./ams --update-node --update-service --update-ams`

    Examples:
    - `./ams --full --auto-update-level=2`
    - `./ams --auto-update --auto-update-level=2`
    - `./ams --auto-update --auto-update-level=all`
