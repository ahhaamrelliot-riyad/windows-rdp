# windows-rdp

A throwaway Windows machine over Remote Desktop, straight from GitHub Actions.
The job starts a `windows-latest` runner, turns Remote Desktop on, opens a TCP
tunnel, and prints the host, port and username on the run's Summary page.

## Use it

1. Actions → **Windows RDP** → *Run workflow*.
2. Pick the tunnel: `bore` (free, no account or card) or `tailscale` (stable private IP).
3. When the **Connection details** step turns green, copy the `mstsc /v:...` line
   from the run summary, or from the **RDP sessions** issue, which the workflow
   updates while the run is still going.

Windows: `mstsc /v:bore.pub:12345` → username `runneradmin`, password = the
`RDP_PASSWORD` secret.

Cancel the run to close the tunnel. The session dies with the job.

## Repository secrets

| Secret | Needed for | What it is |
| --- | --- | --- |
| `RDP_PASSWORD` | always | password for `runneradmin`; use a long random one |
| `TS_AUTHKEY` | `tailscale` only | auth key from the Tailscale admin console |

`NGROK_AUTH_TOKEN` is no longer used: free ngrok accounts refuse TCP endpoints
without a credit card (`ERR_NGROK_8013`), which is why earlier runs failed.

## Warning

This repository is public, so its run logs and summaries are public too: anyone
can read the tunnel address. They still need the password, but keep the password
long, cancel runs when you are done, and make the repository private if you plan
to use this often.
