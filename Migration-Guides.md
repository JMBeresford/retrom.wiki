The following documentation is for helping you migrate from one version of Retrom to another, generally
for versions that have breaking changes. If you are looking to update Retrom to a newer version, see
the [Updating](./Updating) guide.

## v0.7.30

Under construction

## v0.7.0

### Docker Changes

#### Permissions Changes
Retrom now handles docker permissions in a more standard and flexible fashion. If you encounter permissions issues such as

```
Could not execute usermod, is the container not running as root?
If rootless mode is enabled, use the --user flag to specify a user with the correct permissions
for your host system. So long as the user and group IDs are the same in the container as they are
on the host, you can *probably* ignore resulting permission errors.
Retrom may not work correctly if the user and group IDs are not set correctly!!!
```

make sure of the following:

- You are not running the container as a non-root user ( generally, you should omit *any* `user` directives when running the container )
  - The container must run as root initially to ensure that file permissions for Retrom's internals are updated and correct
  - The entrypoint of the container will ultimately run the server as a __non-root__ user, after doing the above
- If you have bind-mounted volumes that have certain restrictions on your host machine, make sure you pass env vars `PUID` and `PGID` to make the server run under those id's ( see example below )

For example, if your library folder `/my/library` on your host machine ( let's assume a unix system here ) is only accessible by your current user:

Find your user's IDs with:

```sh
id

# or `id {user}` for some other user
```

Note the `uid` and `gid` ( let's assume `1000` and `1000` here ) from that output, and use it in your docker-compose.yml like so:

```yml
services:
  retrom:
    # user: DO NOT INCLUDE THIS
    environment:
      PUID: 1000 # the uid
      PGID: 1000 # the gid
    volumes:
      - /my/library:/app/library
```


#### Volume Changes
The directory for the embedded database in the retrom Docker container has changed from `/app/data` to `/app/data/db`.
This was done in order to better organize the data directory and because the DB requires specific permissions on its own directory. For those
using the embedded DB prior to this version, you may notice that your data has been "lost". You can follow these steps to ensure that you
retain your data:

1. Access the container's `/app/data` directory, either via shell access to the container or on the host machine if using a
   bind mount ( [see the installation docs for more info](./Installation#docker) )

2. If you have already updated, you may see a `db/` directory in the `/app/data` directory. If so, remove the entire
   `db/` directory and its contents. ( e.g. `rm -rf /app/data/db` )

3. Move _all_ files and directories from `/app/data` to `/app/data/db`, creating the new directory if needed.
   ( currently, the data directory is used exclusively by the DB -- but this is subject to change )

   ex:

   **before**:

   ```devicetree
   app/
     data/
       PG_VERSION
       base
       ...
   ```

   **after**:

   ```devicetree
   app/
     data/
       db/
         PG_VERSION
         base
         ...
   ```

> [!WARNING]
> Note that the container still expects the `/app/data` directory to be present as a volume, so you should not alter the volume definition
> in your compose file! The `db/` directory is expected as a _subdirectory_ of the `data/` volume.

## v0.5.0

### Docker Changes

The default `config/` directory location in the retrom docker container has changed from `/config` to `/app/config`

You can generally avoid issues by updating your `docker-compose.yml` file to reflect the new location.

ex:

```diff
services:
  retrom:
    volumes:
-      - retrom-config:/config/
+      - retrom-config:/app/config/
```
