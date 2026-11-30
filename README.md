# raghad-tick: the 5-minute notification timer

Calls the Raghad app's notification timer (`/api/push/tick`) every 5 minutes,
so reminders arrive on time. Vercel's free plan only allows a daily timer.
The repository holds no code and no secrets: the URL and the secret are
encrypted GitHub Actions secrets.

## Set it up (about 2 minutes, run in Git Bash from `d:\NEW PROJECT`)

```bash
# 1. Make a folder for the tiny repo and copy these files in
mkdir -p ~/raghad-tick && cp -r docs/build/raghad-tick/. ~/raghad-tick/ && cd ~/raghad-tick
git init -b main && git add . && git commit -m "chore: notification timer"

# 2. Create the public repo on your GitHub and push (public = free at this frequency)
gh repo create raghad-tick --public --source . --push

# 3. Give it the timer address and the secret (the secret is read from the
#    project's .secrets/prod.env and never shown on screen)
printf '%s' "https://raghad-app.vercel.app/api/push/tick" | gh secret set TICK_URL
node -e "process.stdout.write(require('fs').readFileSync('d:/NEW PROJECT/.secrets/prod.env','utf8').match(/^CRON_SECRET=(.*)$/m)[1].trim())" | gh secret set CRON_SECRET

# 4. Run it once by hand and check it worked
gh workflow run tick.yml && sleep 30 && gh run list --limit 3   # expect: completed  success
```

In late January 2027, open the repository's Actions tab and check `tick` is
still running every 5 minutes (the keepalive job should keep it enabled).
