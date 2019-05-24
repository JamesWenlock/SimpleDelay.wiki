# Summary
Every time a new feature is being added to the SimpleDelay plugin or a bug is being fixed, a feature branch should be made and contain the changes for that work item. This page describes the steps required to complete this process.

# Process
1. Pull the latest changes on the master branch `git pull`
2. Create a new branch with `git branch <your branch name here>`
3. Checkout the new branch `git checkout <your branch name here>`
4. Once you've committed changes with `git commit -m <your message here>`, if the branch does not exist on GitHub, you'll have to push them with `git push -u origin <your branch name here>`. Afterwards, you can simple push your changes with `git push`
5. After completing the feature / bug fix on the feature branch, submit a pull request to merge the feature branch into master through GitHub.
6. Once the changes have been reviewed, the PR can be merged into master and the branch can be delete. Make sure to switch off of the branch locally with `git checkout master` and to pull the merged changed with `git pull`.
