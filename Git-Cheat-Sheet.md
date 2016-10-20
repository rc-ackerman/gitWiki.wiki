# Git Command Line Cheat Sheet

## Important Terms
  1. Local - Location describing any branch, commit, or file (changed, created, or deleted) that has not been pushed
  2. Remote - Location describing any branch, commit, or file that has been pushed by you or anyone else
  3. Commit - Unlike SVN, a git commit can be exceedingly small (e.g. commenting out a single line). Smaller commits are better in the case of git as it allows you to have more specific control over things, including single-commit rollbacks, or being able to cherry-pick a single commit from one branch to another
  4. Branch - Branches can have sub-branches ad infinitum. In this manner you can develop multiple parts of a single feature separately, where it makes sense
  5. Index File - The git index file is basically a list of branches and what revision each branch is currently on

## Git Commands

  >###### Note - Most of this is going to be geared towards command line usage, which is recommended

  >###### Side note - The order of these is roughly the order that most people will use them in a standard workflow

  1. Clone - `git clone <repo_url> <*directory*>` is similar to svn checkout. It creates a local copy of the repo using the (optional) directory argument.

    * Example - `git clone ssh://git@192.168.8.5/CRM/test14.git MyRepo/` will create a local copy of test14.git repo in the relative directory of MyRepo/

  2. Checkout - `git checkout <branch_name>` will change your local repo to the given branch name. This is one of the biggest differences between git and svn, as you can readily switch without redownloading the whole repo.

    * Example - `git checkout Scrum_32` will switch from the current working branch to Scrum_32

  3. Branch - `git branch <branch_name>` will *create* a branch off of the current working branch.

    * Example - `git branch temp_branch`

  4. Fetch - `git fetch` is an important command as it grabs an index of all branches and what "revision" (identified by SHA1 numbers in git) each branch is on, WITHOUT updating your local files or data.

  5. Pull - `git pull origin <branch_name>` is similar to svn update. However depending on the usage, it can also merge branches, so it needs to be used with caution.

    * Example - `git pull origin Scrum_32` will update the index file (the same as `git fetch`) and then update all your local files with the changes from the index file.

    * Merge Example - Let's assume you're on branch Scrum_32. `git pull origin Scrum_31` will merge all changes from Scrum_31 into Scrum_32 locally. This will not update the remote branches until the next `git push`

  6. Status - `git status` will simply output all files with any changes inside of them, and will output files to **be** committed (have been called in `git add`).

  7. Diff - `git diff <file_name>` will output all changes in the file passed

  8. Add - `git add <file_name>` will add to the commit index, which when the next `git commit` is called, will create a local commit with all of the files added.

  9. Commit - `git commit -m <commit_message>` will commit files that have been added to the current commit index with the message passed.

  10. Push - `git push origin <branch_name>` will push *local* commits to the remote branch.

  > Other Useful Commands - USE WITH CAUTION

  1. Reset - `git reset` will reset ALL changes to the HEAD (the current revision that your branch is sitting at)

  2. Checkout - An alternate syntax for `git checkout` is `git checkout <*branch_name*> -- <file_names>` Instead of checking out a branch, it will check out the file from the HEAD revision. Effectively the same as `git reset` but for a single file at a time.
    * This will support multiple, space-separated values for the `<file_names>` argument.
    * If the optional argument `<branch_name>` is passed, this will checkout from the HEAD revision of the index file for the given branch name. This can be useful for pulling an unmerged file from another branch into your current local branch if it has useful/needed functionality.


## Git Configuration
  When using git in the command line, you're able to set a bunch of configuration options in order to make your life a little easier. The first part of this section will contain the basics, the second part will have some things that are a bit more advanced.

  #### Basic Git Configuration
  >The Global flag in most of these commands will just set it for all repos and branches on your vagrant box. This is recommended so you only have to do this once.

  1. `git config --global user.name "<user_name>"`
    * This will set the author name for all of your commit messages. The quotation marks are important, as it "expects" a first and last name.
  2. `git config --global user.email "<user_email>"`
    * Also for the commit messages, this attaches an email address for the author.
  3. `git config credential.helper store`
    * This command will store your entered username and password for multiple pushes/pulls.

  >Some slightly more advanced ones. Not always needed.

  1. `git remote add <name> <repo_url>`
    * This is going to be most helpful when also updating documentation (which isn't always, obviously), as you can add, say `wiki` to the remote that way you can just update it from the command line.
    * Example - `git remote add wiki https://github.com/rc-ackerman/gitWiki.wiki.git`
