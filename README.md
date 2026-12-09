# windows-rdp

A throwaway Windows machine over Remote Desktop, straight from GitHub Actions.
The job starts a `windows-latest` runner, turns Remote Desktop on, opens a TCP
tunnel, and publishes the address on the run summary and in the **RDP sessions**
issue while the run is still going.

## Use it

1. Actions → **Windows RDP** → *Run workflow*.
2. Pick the tunnel: `pinggy` (public `host:port`, no account) or `tailscale`
   (private, stable IP inside your tailnet).
3. Wait for the **Connection details** step, then copy the `mstsc /v:...` line
   from the run summary or from issue **RDP sessions**.
4. Connect with user `runneradmin` and the `RDP_PASSWORD` secret.

Cancel the run to close the tunnel; the machine dies with the job and keeps
nothing.

## Limits

- `pinggy` free sessions end after 60 minutes, and the address changes per run
  (free pinggy gives a new random port each time).
- GitHub kills any job after 6 hours.
- The tunnel is public: only the Windows password stands in front of it. Use a
  long `RDP_PASSWORD` and cancel runs you no longer need.

## Repository secrets

| Secret | Needed for | What it is |
| --- | --- | --- |
| `RDP_PASSWORD` | always | password for `runneradmin`; use a long random one |
| `TS_AUTHKEY` | `tailscale` only | auth key from the Tailscale admin console |

`NGROK_AUTH_TOKEN` is no longer used: free ngrok accounts refuse TCP endpoints
without a credit card (`ERR_NGROK_8013`).

## Warning

This repository is public, so its run logs, summaries and issues are public
too: anyone can read the tunnel address. They still need the password, but make
the repository private if you plan to use this often.
