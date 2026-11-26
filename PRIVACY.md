# Radicale on TOS privacy policy

The NAS administrator operates this installation. Radicale processes user identifiers, electronic calendars, contacts, collection metadata and authentication information so that authorized devices can synchronize their collections. This package stores the collections and bcrypt password hashes on the NAS. Application logs can include network addresses and request information.

The supplied storage and authentication are local. Distribution services and container registries receive requests for installation packages and updates. Connections from calendar or contact clients are authorized by the administrator. Configure TLS for access beyond a trusted LAN and review any external authentication or proxy service before enabling it.

Calendar and contact entries persist until edited or removed by an authorized user. Backup copies and client caches can retain older values. Request access, correction or deletion through the NAS administrator and remove affected client copies where applicable. Limit access to the data directory and backups.

For package issues, use this repository without attaching private calendars, contacts or credentials.
