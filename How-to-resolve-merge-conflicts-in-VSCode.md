# How to resolve merge conflicts in VSCode	

## Basic steps
- **Checkout into feature branch**: `git checkout <feature-branch>`
- **Run a fetch**: `git fetch`
- **Merge master branch**: `git merge origin/master`
- **Fix merge conflicts**: Fix conflicts in files listed under Merge in the Source Control tab then click the plus sign button to stage the fixed change
- **Commit changes**: Blue commit button or `git commit -m <message>`
- **Push changes**: `git push`
- **Check DevOps**: Check PR in DevOps to make sure no more merge conflicts exist
