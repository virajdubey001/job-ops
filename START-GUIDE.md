# How to start job-ops in Claude

job-ops is a personal job search assistant. It checks if a job is still open, scores how well it fits your CV, and drafts a tailored CV and answers. It never applies for you. You review everything and press Submit yourself.

Important: job-ops runs in the Code tab of the Claude desktop app, not in the normal Chat window or on the website.

## Part A: Upload to GitHub, then rename 2 files

1. Unzip the zip. Open the unzipped folder.
2. In your GitHub repository click Add file, then Upload files. Drag in the CONTENTS of the folder (the claude-plugin folder, plugins folder, README.md, START-GUIDE.md). Click Commit changes.
3. Rename file 1:
   - Open claude-plugin/marketplace.json in the repository and click the pencil (Edit) icon.
   - Click in the file name at the top. Press Home, type a dot so it reads `.claude-plugin/marketplace.json`. Commit changes.
4. Rename file 2:
   - Open plugins/job-ops/claude-plugin/plugin.json and click the pencil icon.
   - Change the path so it reads `plugins/job-ops/.claude-plugin/plugin.json` (add a dot before claude-plugin). Commit changes.
5. Check the top of your repository now shows a folder called `.claude-plugin`. If an empty `claude-plugin` folder is left over, ignore it.

## Part B: Install in Claude

1. Open Customize, then Plugins in the Claude desktop app.
2. Select Add, then Add marketplace. Enter `virajdubey001/job-ops` and click Sync.
3. Open Discover, find job-ops, select Add.
4. Open the Code tab, start a new session, and type /job-ops:job-ops or paste a job link.

Your data is saved in a folder called job-ops-data in your home folder.
