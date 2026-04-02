# Deploy to Production

Deploy the current code to Vercel via GitHub.

## Steps

1. **Check for uncommitted changes** — Run `git status`. If there are changes, stage and commit them with a descriptive message.

2. **Push to main** — Run `git push origin main` to back up to GitHub.

3. **Deploy to production** — Run `git push origin main:production` to push the main branch to the production branch. Vercel auto-deploys from the production branch.

4. **Confirm** — Tell the user the deploy is in progress and they can check status at https://vercel.com. Remind them that Vercel builds take 1-2 minutes.
