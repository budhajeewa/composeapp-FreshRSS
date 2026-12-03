# FreshRSS Compose App

A self-hosted feed reader in the Google Reader tradition: subscribe to blogs, news, and comics, read them in a clean interface, and refresh on a schedule. Feeds and settings live in `./data` with SQLite by default.

## Try it

1. Copy `.env.example` to `.env`.
2. Start it with `compose up -d` (or `podman compose up -d`) and open http://localhost:8081 (or your `PORT_UI`).
3. Complete the one-minute web setup (keep the default SQLite database) and create the admin user.
4. Subscribe to a feed, wait for the scheduled refresh (or refresh manually), and restart the app (`compose restart`) to confirm everything survived.

## Running as non-root

This sample runs the container as your own user (`user: "${UID:-1000}:${GID:-1000}"`) instead of root. Two things make that work: `UID` and `GID` must be exported in your shell (they default to `1000:1000` when unset, so check they match your user and the owner of `./data` — see `id -u` and `ls -la`), and Apache is told to listen on the unprivileged port 8080 (`LISTEN`) instead of 80, so no special setup is needed. Launchers that don't pass `UID`/`GID` through run the container as `1000:1000`.

## Credits

App icon and artwork belong to the [FreshRSS project](https://github.com/FreshRSS/FreshRSS). FreshRSS itself is free software under the [GNU Affero General Public License v3.0](https://github.com/FreshRSS/FreshRSS/blob/edge/LICENSE.txt).
