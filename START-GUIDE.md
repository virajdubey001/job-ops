# How to start job-ops in Claude

job-ops is a personal, open-source style job search assistant. It checks if a job is still open, scores how well it fits your CV, and drafts a tailored CV and answers. It never applies for you. You review everything and press Submit yourself.

**Important:** job-ops runs in the **Code tab** of the Claude desktop app. It does not work in the normal Chat window or on the website.

## Part A: Publish it once (about 5 minutes)

A marketplace is just a GitHub repository, so you need to upload this folder once.

1. Create a free account at https://github.com if you do not have one.
2. Click **New repository**. Name it `job-ops`. Choose **Public** (needed so Claude can fetch it). Do not add a README. Click **Create repository**.
3. On the empty repository page, click **uploading an existing file**.
4. Unzip `job-ops.zip` on your computer. Drag the **contents** of the unzipped `job-ops` folder (the `.claude-plugin` folder, `plugins` folder, `README.md`, `START-GUIDE.md`) into the upload area. The `.claude-plugin` folder is hidden on some systems: on Windows open File Explorer, View, Show, Hidden items.
5. Click **Commit changes**.

## Part B: Install it in Claude

1. Install and open the Claude desktop app from https://claude.ai/download and sign in.
2. Open **Customize**, then **Plugins**.
3. Select **Add**, then **Add marketplace**. Paste your repository path and confirm:
   `YOUR-GITHUB-USERNAME/job-ops`
4. Open **Discover**, find **job-ops**, and select **Add**.
5. (Optional) Open the marketplace you added and switch on **Sync automatically**.
6. Open the **Code** tab and start a new session.
7. Type `/job-ops:job-ops`, or just paste a job link.
8. Finish setup by chatting. It asks for your CV, the roles you want, and anything you will not do. You do not need to edit any files.
9. Try it on one job. Paste a job link or description and read the result.

## Where your files are saved

Your CV, profile, tracker, reports and tailored applications are saved on your computer in a folder called `job-ops-data` in your home folder. Plugin updates never touch them.

## Using the terminal instead (Claude Code)

Run these two commands one at a time:

`/plugin marketplace add YOUR-GITHUB-USERNAME/job-ops`

`/plugin install job-ops@job-ops`

## If something does not show up

- **Plugin not listed in Discover:** check the repository is Public and that `.claude-plugin/marketplace.json` is at the top level of the repository.
- **Add marketplace fails:** check the path is exactly `username/job-ops` with no spaces or https.
- **Command not found:** type `/` in the Code tab and look for `job-ops`.

All the best!
