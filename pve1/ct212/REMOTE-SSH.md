# SSH To The Job-Extractor Server

The server is reached at `jobx-mkssh.thejobhelpers.com` through Cloudflare. Before SSH
connects, Cloudflare asks you to sign in with your email. Only approved emails get in. A
sign-in lasts a month.

## One-Time Setup

1. Install `cloudflared`:
   - **Windows:** `winget install --id Cloudflare.cloudflared`
   - **macOS:** `brew install cloudflared`
   - **Linux:** see <https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/>
2. Add this to your SSH config (`~/.ssh/config`, on Windows `C:\Users\<you>\.ssh\config`):

   ```
   Host jobx-mkssh.thejobhelpers.com
     ProxyCommand cloudflared access ssh --hostname %h
   ```

## Connecting

```
ssh <your-username>@jobx-mkssh.thejobhelpers.com
```

A browser tab opens for the Cloudflare sign-in. Enter your email, then the code Cloudflare
emails you, or use Google. SSH then asks for your password.

**First login:** you are asked to change the password you were given. Enter the current
one, then a new one twice. SSH may disconnect afterwards; connect again with the new one.

VS Code Remote-SSH uses the same SSH config, so pick `jobx-mkssh.thejobhelpers.com` from
its host list.

## What Is There

- **Code:** `/opt/job-extractor` (read-only). Changes go through GitHub: a push to `main`
  of `TheJobHelpers/job-extraction` deploys automatically.
- **Logs:** `/opt/job-extractor/logs/cron.log` (today's run; older ones are `cron.log.1`,
  `cron.log.2.gz` and so on). Also in Better Stack.
- **Daily run:** 02:00 UTC (07:30 Sri Lanka time).
- **No sudo.** The credentials file `.env` is not readable. Ask Roshana for anything that
  needs root.

## If It Fails

- **Browser never opens:** copy the URL the terminal prints into a browser.
- **"That account does not have access":** your email isn't on the list. Ask Roshana.
- **Host key prompt on first connection:** expected; answer `yes`.
