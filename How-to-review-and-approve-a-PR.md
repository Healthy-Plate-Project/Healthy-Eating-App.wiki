1. Choose a PR in the "PR Code Review" column in the projects page.
2. Look at the changes to the codebase in the "Files Changed" tab.
3. If it was a simple change that you feel does not need testing, then skip to step 16.
4. If you feel you need to test the code then go on to step 5.
5. Copy the feature branch name at the top of the page, for example: `john/test`
6. Go to VSCode.
7. `git checkout develop`
8. Checkout to the feature branch, for example: `git checkout john/test`
9. `git pull`
10. Make sure your terminal is in the parent directory.
11. `npm i`
12. `npm run develop`
13. Test new feature in browser.
14. If it works and the code looks good to you, then don't make any changes and checkout back to develop `git checkout develop`
15. If it doesn't work and/or the code needs revising, make comments on the PR page in Github and let the developer know.
16. Go back to the "Conversation" tab and click the green "Merge Pull Request" button and you are now done.

***Notes: 

When you merge & close a PR, it will automatically move the feature ticket to the "Closed Tickets" column and move the PR ticket to the "Merged PR" column and merge the feature branch code into the develop branch.
