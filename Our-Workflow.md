We use git flow as our main workflow pattern. Git flow can be read about in detail [here](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). Put simply, branches are created for each feature, and subsequently merged back into master once the feature is completed and reviewed. Here is a breakdown of the steps you should take to create a new feature

1. Checkout the main branch: `git checkout main` 
2. Pull latest changes from the main branch `git pull`
    - Now you have the latest changes from main on your local computer
3. Create a new branch for your feature: `git checkout -b <BRANCH NAME HERE>`
    - Your branch name should be related to the feature/trello card you are referencing. If the feature card says "Fix how admins interact with user details page" your branch name should be "fix-admin-user-interaction".
    - Branches should only be lowercase and use - to space words.
    - Verbose branch names are best.
4. Push your branch to github `git push -u origin <BRANCH NAME HERE>`
5. Make changes and use `git add .`, `git commit -m`, and `git push` flow to push changes
    - Commit messages should always be reasonably descriptive.
    - Commit very often. Push often.
6. When changes are complete, make a [pull request](https://github.com/YasiTL/backpat/wiki/Pull-Request-Format) into main
7. Delete your branch on github once the pull request has been approved.
