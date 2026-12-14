# dCache AIO (dCache all-in-one)

A script that sets up a nice simple dCache all-in-one server.
It can be used to test functionality and try out specific versions of dCache.

Setting up a dCache instance using the [dcache book](https://www.dcache.org/manuals/Book-10.2/) 
can be time consuming. This script will make it easy to get started and can be used as guide to see which steps are needed to get to a running instance and how to configure a [hsm](https://www.dcache.org/manuals/Book-10.2/cookbook-writing-hsm-plugins.shtml) tape-backend.<br>
❢ Currently this script is not yet fully idempotent. Which means running it multiple times might cause things to break. Generally this should be fine but don't count on it.


Features:
- Optionally adds a fake tape backend (with `--hsmbase`)
  - using a simple (hsm) ruby script to copy files to a secondary directory
  - add a tape pool which is configured to use this script hsm script
- Installs PostgreSQL and dCache.
- Configures PostgreSQL for dCache.
- Sets up firewall rules.
- Generates a self-signed host certificate, unless `/etc/grid-security/hostcert.pem` and `hostkey.pem` already exist; an existing pair is reused.
- Sets up a webdav door with https
- Sets up a frontend/api door with https
- Supports interactive mode for input if parameters aren't provided.

You'll need to specify two values or you will be prompted to give them.

- the data directory: dCache will store its data here. If it doesn't exist yet, the script offers to create it.
- the password for the test user. Username is already set to "tester".

Optionally, you can specify a location for the fake tape backend (`--hsmbase`): files which are set to be transfered to tape by the hsm script will be stored here. If the directory doesn't exist yet, the script offers to create it. Without it, no tape backend is set up. In interactive mode, the script asks whether you want one.

The script must be run as root.

Example:

    ./dcache_aio.sh --datadir=/srv/dcache --passwd=secret --hsmbase=/srv/fake-tape

Tested on AlmaLinux 9.6 and 10<br>
minimal 2 cpu and 2GB memory

The script installs PostgreSQL 18 from postgresql.org. If another PostgreSQL service is
running or enabled, the script exits, because both would use the same port.

An existing `/etc/dcache` directory is moved as a whole to `/etc/dcache.old`, so config
files that belong together stay together. Older backups are kept as `/etc/dcache.old.~1~`,
`/etc/dcache.old.~2~`, etc. An existing `/etc/grid-security/storage-authzdb` is backed up
the same way.

## dCacheView

The web interface, dCacheView, is available at https://localhost:3880/, or at
`https://<hostname>:3880/` if the server can be reached from outside. For uploads and
downloads, it uses the WebDAV door on port 2880 of the same host name.

With a self-signed certificate, open both ports in your browser, using the same host name
(e.g. https://localhost:3880/ and https://localhost:2880/), and accept the certificate.
Otherwise uploads and downloads may fail.

If the server can't be reached directly, for example a VM behind NAT, you can forward both
ports with ssh and use the localhost addresses. Keep the port numbers the same:

    ssh -L 3880:localhost:3880 -L 2880:localhost:2880 <user>@<server>

To make downloads work in a browser with a self-signed certificate, the script sets
`webdav.redirect.on-read = false`: the WebDAV door relays the data, instead of redirecting
the client to a pool. In a production environment, you do want these redirects (the dCache
default), because they perform and scale much better. The pools then need host certificates
that the clients trust.

## Warning

❢ DON'T RUN THIS ON A PRODUCTION SERVER!<br>
❢ Use on a test system only, at your own risk!
