buen dia banda. Esto es un recuerdo de que esto no esta con npm, esta con pnpm para correrlo se necesitara instalar pnpm

## Supabase Keepalive
This project includes a Supabase keepalive mechanism to prevent the Supabase Free tier project from being paused due to inactivity.

### How it works
1. `supabase-keepalive.sql`: A standalone SQL migration that safely creates a schema (`api`), an internal state table (`supabase_keepalive`), and an idempotent RPC function (`keepalive()`) that simply upserts a single row to ensure database activity.
2. A cron job on the VPS (`/etc/cron.d/keepalive-palacio`) runs `/usr/local/bin/keepalive-palacio.sh` twice a day (08:15 and 20:15). The script reads the Supabase URL and anon key from `/srv/palacio/compartido/.env` and logs each call to `/srv/palacio/registros/keepalive.log`.

It used to be a GitHub Action, but GitHub disables scheduled workflows when a repo has no activity for 60 days, so it was moved to the VPS.

### Testing Manually
1. Run the `supabase-keepalive.sql` script in your Supabase SQL Editor.
2. On the VPS, run `sudo -u palacio /usr/local/bin/keepalive-palacio.sh` and check the last line of `/srv/palacio/registros/keepalive.log`. You should see `HTTP 200 {"ok" : true, "timestamp" : "..."}`.

### Disable or Adjust Schedule
Edit the schedule in `/etc/cron.d/keepalive-palacio` on the VPS, or delete that file to disable it.
