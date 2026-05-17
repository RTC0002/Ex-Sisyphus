This document explains how to:
    Set up the project
    Work in Enfusion Workbench
    Use VS Code to commit changes
    Create branches for features
    Avoid conflicts
    Publish updates to the Steam Workshop
The goal is single person is a point of failure.

Requirements
    a. Software
        i. Arma Reforger Tools
        ii. Visual Studio Code
        iii. Git (installed automatically with VS Code on Windows)
        iiii. Steam account with Workshop permissions (Collins with sort this)

Accounts
    a. GitHub account
    Access to the repo:
    https://github.com/RTC0002/Ex-Sisyphus

Cloning the Repository
    1. Open VS Code
    2. Press Ctrl+Shift+P
    3. Type Git: Clone
    4. Paste the repo URL: https://github.com/RTC0002/Ex-Sisyphus.git
    5. Choose a folder to clone intoL: C:\Users\collins2125\Documents\My Games\ArmaReforgerWorkbench\addons\
    6. When VS Code asks “Open cloned repository?”, click Open
    7. This creates your local working copy.

Opening the Mod in Workbench
    1. Launch Arma Reforger Workbench
    2. Open Project

Creating a feature branch (VS Code)
    1. Source control 
    2. Bottom‑left corner → click the branch name
    3. Select Create new branch
    4. Name it something like:
        feature/world-update
        feature/uk-faction
        feature/mission-rework
    5. Always work on your own branch.

Making Changes
    1. In Workbench
    2. Edit worlds, prefabs, configs, scripts, etc.
    3. Save normally. Workbench will writes into your repo folder.
In VS Code
    1. You’ll see changed files in the Source Control panel.

Committing Changes
    1. In VS Code
    2. Open the Source Control panel
    3. Review your changed files
    4. Click + to stage them
    5. Type a commit message (Make is discriptive)
    6. Click the Commit button (Should look like a tic)

Always pull before starting:
    1. Click Sync Changes this prevents conflicts.

🔀 9. Merging Your Work
When your feature is ready:

Push your branch

Go to GitHub

Open a Pull Request

Another team member reviews it

Merge into main or dev

This keeps the project stable.

Publishing Changes
Anyone with Workbench permissions can publish.
    1. Open the project in Workbench
    2. Go to Workbench then Publish
    3. The mod will upload using the Workshop ID in addon.gproj.