1. Choose feature ticket you want to work on in the "New Tickets" column, if the ticket is still a "Draft" then click the menu button and click "Convert to Issue".
2. Move the feature ticket into "Active" tab and assign yourself to the ticket.
3. Go to VSCode
4. `git checkout develop`
5. `git pull`
6. Create new feature branch with your name at beginning `git checkout -b john/test-branch`
7. When code is ready to push, `git add -A`
8. `git commit -m "Test commit"`
9. `git push`
10. Go to Github then the "Pull Request" tab, there should be a message saying that you just pushed a new branch with the new branch name, click on "Compare & Pull Request".
11. Add reviewer(s).
12. Add Healthy-Eating-App project in the "Projects" area.
13. Add comments describing all the details of all the additions/changes you made to the codebase.
14. Click green "Create Pull Request" button.
15. Add the feature ticket under the "Development" area to connect the PR to the ticket.

***Notes: 
This process will automatically move the feature ticket from the "Active Tickets" column to the "Closed Tickets" column. It will also create a PR ticket and place in the "PR Code Review" column. 

Once the PR has been reviewed and approved by another team member, it will automatically merge with the Develop branch and the PR ticket will move from the "PR Code Review" column to the "PR Merged Column" and therefore finishing this entire process. 

If you see an error in your terminal when you try to `git push` like this:

`fatal: The current branch john/test4 has no upstream branch.`

`To push the current branch and set the remote as upstream, use`

   `git push --set-upstream origin john/test4`

Then use this command:

`git config --global push.default current`

Then try `git push` again.

Remember, you should never have to git push into the develop or main branches on your local machine, only your own feature branches.