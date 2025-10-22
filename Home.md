This page is to describe operations for project development and maintenance.

## Environment Setup

### Clone Repo Locally and Start Work

1. Note that GitHub requires SSH keys to make commits, so if you don't have any SSH keys for your account, [add them according to the instruction](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
1. Clone the repo by SSH or GitHub CLI, not HTTPS
1. Set the repo as current directory in work terminal or, if embedded IDE terminal will be used, open it in the IDE as a new project
1. Ensure that default git credentials are set properly; otherwise commits will be shown from the wrong user, who may not be matched with your account so easily (the user will be added to contributors, and it will be hard to remove it)
   ```bash
   git config --list
   ```
   1. Check that user name (`user.name`) fits to the name you want to use in this repo
   1. Check that user e-mail (`user.email`) _equals to the primary e-mail of your GitHub account_ (otherwise commit will appear from another user)
   1. If corrections are needed, you can change the settings locally for this repo
      ```bash
      git config --local user.name "Name Surname"
      git config --local user.email "name.surname@main-acc-email.com"
      ```
1. Create and setup virtual environment (using Python 3.12 is important, because exactly this version will be used every time when environment is sourced; the used Python version is defined in [Design Doc](../../blob/master/research/DESIGN.md#python))
   ```bash
   python3.12 -m venv .venv
   source .venv/bin/activate
   ```
1. Install Python requirements in virtual environment:
   ```bash
   pip install -r requirements.txt
   ```
1. Load the data files through DVC
   ```bash
   dvc pull
   ```
   1. To get the files, you will have to enter server password manually

Environment is ready for development, and if data files are not modified, you can use regular `git pull`, `git add`, `git commit`, `git push` commands. If data files are changed, you need to reflect this both in DVC and Git as it is [described below](#commit-changes-in-data-files).

### Continue Work with Cloned Repo

1. Set the repo as current directory in work terminal or, if embedded IDE terminal will be used, open it in the IDE as a new project
1. Setup virtual environment (may be done automatically by some IDEs)
   ```bash
   source .venv/bin/activate
   ```
1. Update code state from Git
   ```bash
   git pull
   ```
   1. `git pull --rebase` can be used if you have non-pushed commits for non-conflicting files, to avoid an extra empty commit during auto-merge
1. Update data files from DVC:
   ```bash
   dvc pull
   ```
   1. To get the files, you will have to enter server password manually

Environment is ready for development, and if data files are not modified, you can use regular `git pull`, `git add`, `git commit`, `git push` commands. If data files are changed, you need to reflect this both in DVC and Git as it is [described below](#commit-changes-in-data-files).

### Commit Changes in Data Files

1. (optional) Check if data files were changed and any related actions are needed
   ```bash
   dvc status
   ```
1. Commit the changes to local DVC stage (this will also update `*.dvc` files, which are tracked by Git)
   ```bash
   dvc commit
   ```
1. Push the changed files to the remote server
   ```bash
   dvc push
   ```
   1. To upload the files, you will have to enter server password manually
1. To let other users access new version of the files, you need to commit the changed `*.dvc` files to Git repo (this can be done together with other corresponding changes in the code)
   ```bash
   git commit -a
   git push
   ```

## DVC Tracking Scheme

There is [an introduction video on YouTube](https://www.youtube.com/watch?v=QYNgWWearZ4&t=38s) for ~8 min with DVC main concept.

(if diagram below is not rendered [?GitHub lags?], refresh the page or press a button with arrows below)
```mermaid
graph TD
  classDef gitBranch fill:#a9a9f5
  classDef dvcBranch fill:#f6cef5
  subgraph "Local Git repo"
    stage_git["Local Git stage<br>(.git/ directory)"]:::gitBranch
    stage_dvc["Local DVC stage<br>(.dvc/ directory)"]:::dvcBranch
    dvc_tracked_files["DVC tracked files: *.dvc"]:::gitBranch
    dvc_local_files["Local data files"]:::dvcBranch
    project_files["Other project files: source code, settings"]:::gitBranch
  end
  remote_git["Remote Git repo (GitHub)"]:::gitBranch
  remote_dvc[("Remote DVC storage<br>(remote server)")]:::dvcBranch
  dvc_tracked_files-- "store checksum of" -->dvc_local_files
  project_files-- "use" -->dvc_local_files
  stage_git-- "> git push" -->remote_git
  remote_git-- "> git pull --rebase" -->project_files & dvc_tracked_files
  project_files & dvc_tracked_files-- "> git commit" -->stage_git
  stage_dvc-- "> dvc push" -->remote_dvc
  remote_dvc-- "> dvc pull" -->dvc_local_files
  dvc_local_files-- "> dvc commit" -->stage_dvc
```
