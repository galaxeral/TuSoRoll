# Tuso RNG — web deployment

This is the browser/multiplayer build of Tuso RNG v1.8.8, prepared for a free
[Render](https://render.com) web service. The desktop installer is still
distributed from the GitHub release.

## Deploy on Render (free, no card)

1. Open the Render blueprint link for this repository:
   `https://render.com/deploy?repo=https://github.com/galaxeral/TuSoRoll`
2. Sign in with GitHub.
3. When Render asks for `TUSO_DB_KEY`, paste the long random key from the
   deployment notes (it must stay secret — it is not in this repository).
4. Click **Apply** / **Deploy**.

Render builds with `npm install` and runs `npm start`. The public URL is shown
on the service dashboard.

## Persistence on the free plan

Render's free filesystem is ephemeral, so `database.json` is snapshotted into
`database.json.enc` using AES-256-GCM. A GitHub Actions workflow runs every ten
minutes, wakes the service, downloads the encrypted snapshot, and force-pushes
it to the `db-backup` branch. On boot, `index.js` restores and decrypts that
snapshot before the server starts.

- `TUSO_DB_KEY` = encryption passphrase (Render environment only)
- `TUSO_DB_BACKUP_URL` = optional override for the raw snapshot URL
- Without `TUSO_DB_KEY`, the server uses a plain local `database.json` exactly
  like the desktop install.

The workflow needs the repository variable `TUSO_APP_URL` set to the deployed
Render URL (for example `https://tuso-rng-galaxeral.onrender.com`). Until it is
set, the workflow is skipped.

## Local run

```sh
npm install
npm start
```

The server listens on `PORT` or `13520`.
