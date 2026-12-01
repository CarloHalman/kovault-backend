# Kovault backend has moved

The server and the plugin now live together in one repository:
[CarloHalman/kovault](https://github.com/CarloHalman/kovault). This repository is no longer updated.
Its last release is 1.5.2 and it stays here for reference.

## Moving an existing server

Your data stays. It is in the Docker volume `kovault_kovault-data`, and the new repository uses the
same compose project name `kovault`.

1. Back up and stop the old stack, in `docker/` of this clone. Never add `-v`.

   ```bash
   docker compose exec -T kovault-db pg_dump -U kovault -d kovault -Fc > backup.dump
   docker compose down
   ```

2. Clone the new repository and copy your settings and secrets into it, from the root of this clone:

   ```bash
   cd ..
   git clone https://github.com/CarloHalman/kovault /path/to/kovault
   cp docker/.env /path/to/kovault/docker/
   cp docker/secrets/*.txt /path/to/kovault/docker/secrets/
   ```

3. Follow [Upgrading](https://github.com/CarloHalman/kovault/blob/main/docs/upgrading.md#upgrade)
   from step 3. It rebuilds the stack and runs the migrations.

4. Update the plugin to the same version as the server.

## New install

Start from the [kovault README](https://github.com/CarloHalman/kovault#quick-start).
