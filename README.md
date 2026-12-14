# dCache AIO (dCache all-in-one)

A script that sets up a nice simple dCache all-in-one server.
It can be used to test functionality and try out specific versions of dCache.

Setting up a dCache instance using the [dcache book](https://www.dcache.org/manuals/Book-10.2/) 
can be time consuming. This script will make it easy to get started and can be used as guide to see which steps are needed to get to a running instance and how to configure a [hsm](https://www.dcache.org/manuals/Book-10.2/cookbook-writing-hsm-plugins.shtml) tape-backend.<br>
❢ Running the script again makes a new, empty installation. The existing one is set aside as a backup (see below).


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

Example:

    ./dcache_aio.sh --datadir=/srv/dcache --passwd=secret --hsmbase=/srv/fake-tape

Tested on AlmaLinux 9.6 and 10<br>
minimal 2 cpu and 2GB memory

The script installs PostgreSQL 18 from postgresql.org. If another PostgreSQL service is
running or enabled, the script exits, because both would use the same port.

If there already is a dCache installation, the script lists what it found and asks for
confirmation. It then sets everything aside and makes a clean, empty installation. Nothing
is deleted: all parts are renamed with the same suffix, for example `_old_20261214_153000`.
This applies to:

- the configuration: `/etc/dcache` and `/etc/grid-security/storage-authzdb`
- the pool directories in the data directory
- the files in the fake tape directory, if you use `--hsmbase`
- the Zookeeper data in `/var/lib/dcache/zookeeper`
- the PostgreSQL databases `chimera`, `pinmanager` and `bulk`

Backups with the same suffix belong together: an old database can only be used with the old
pools. They keep using disk space until you remove them. If you use a different data directory
or fake tape directory than before, the old directory stays where it is.

The new installation reuses the SSH host key of the admin interface, so ssh clients still
recognize the server.

❢ DON'T RUN THIS ON A PRODUCTION SERVER!<br>
❢ Use on a test system only, at your own risk!
