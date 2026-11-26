# Radicale for TOS 7

Radicale provides CalDAV calendars and CardDAV address books. The TOS package uses the upstream 3.9.2 image on x86_64 and aarch64.

Open Radicale from App Center or visit `http://NAS:19154` on a trusted LAN. The first start creates an `admin` account with a random password. Read the password from `/app-data/.tos-initial-password` inside the container as an authorized NAS administrator. Configure a CalDAV or CardDAV client using the same server and account, or use Radicale's web interface to create a collection. Use a TLS reverse proxy for an untrusted network because HTTP Basic authentication sends credentials with requests.

The application runs as UID and GID 1000. The one-time initializer prepares the `/data/radicale` mount, writes an owner-only configuration and stores user credentials in the bcrypt-protected `users` file. Manage credentials with an htpasswd tool that supports bcrypt and protect the data mount. Remove the initial password file after replacing that credential. Stop Radicale before backing up the data directory, including configuration, credentials and collections. Review the Docker Manager mount and data retention settings before uninstalling.

[Privacy policy](PRIVACY.md) · [Upstream documentation and license](https://github.com/Kozea/Radicale)
