# Try Codebase Brain in 10 minutes (no install)

This is a small sample TypeScript project already wired to [Codebase Brain](https://github.com/0mar-h08/codebase-brain), a GitHub Action that blocks a pull request unless it states its intent, touches only the files it declared, and passes tests the Action runs itself. No signup, no install, and nothing leaves your own GitHub Actions.

## Steps (all in your browser)

1. Click **Use this template**, then **Create a new repository**. Leave "Include all branches" unticked. Open the **Actions** tab; if GitHub asks, click the button to enable workflows.
2. Open `src/billing/webhook.ts`, click the pencil icon, add a line `// try-it` at the end, click **Commit changes...**, choose **Create a new branch for this commit and start a pull request**, name it `try-1`, then click **Propose changes** and **Create pull request**.
3. Wait about a minute. The pull request gets a Codebase Brain comment: `Blocked: intent_missing`. You changed code without saying why.
4. On the Code tab, switch to the `try-1` branch, click **Add file**, then **Create new file**. Name it `.brain/intents/try-it.yaml`, paste this, and commit directly to `try-1`:

   ```yaml
   id: try-it
   scope:
     - src/billing/webhook.ts
   must_be_true:
     - A comment line is added to src/billing/webhook.ts and its behavior stays the same.
   must_remain_false:
     - Adding the comment changes how handleBillingWebhook treats a repeated event id.
   linked_invariants:
     - no-double-charge
   status: active
   ```
5. Wait about a minute. The same comment now shows a pass summary: your intent, the files, and `node --test passed`.
6. Still on `try-1`, edit `src/auth/session.ts`, add a line `// oops`, and commit directly to `try-1`.
7. Wait about a minute. The comment now says `Blocked: undeclared_file` for `src/auth/session.ts`. That folder is off limits in `brain.config.yaml`, and your intent did not declare it.
8. Edit `src/auth/session.ts` again, delete the `// oops` line, and commit. The check goes green again.

## What you just saw

The gate read the pull request itself and ran the tests itself. Nobody had to say "tests passed".

## Use it on your own repo

See the [README](https://github.com/0mar-h08/codebase-brain#readme). It is v1.0.0: TypeScript repos on GitHub only. Questions or trouble: [open an issue](https://github.com/0mar-h08/codebase-brain/issues/new). Please don't paste tokens or secrets.
