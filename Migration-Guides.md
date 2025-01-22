The following documentation is for helping you migrate from one version of Retrom to another, generally
for versions that have breaking changes. If you are looking to update Retrom to a newer version, see
the [Updating](./Updating) guide.

## v0.7.0

### Docker Changes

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
