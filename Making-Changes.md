_If you know how to use Git, all you need to know is to make sure you ran the commit hooks before committing. If you are unfamiliar with Git, keep reading:_

Before you start making any changes, first run `git checkout master && git pull && git checkout -b MY_BRANCH_NAME` to update the repository and create a new branch for your changes.

After completing a small piece of work, commit it to your branch like so:

1. Stage your changes
  * `git add -A` will add _all_ of your local changes to the commit
2. Run `git commit -m "MESSAGE"`
  * Remember to write your message in the _imperative_ mood (eg. `change background color`, not `changed background color` or `changing background color`)
  * It will run all the tests and code quality checks for the modified files
  * These tests make sure your code will conform to the style and quality of the rest of the EC codebase and should prevent accidentally breaking things
  * If you really need to bypass the commit hooks, you can run `git commit -n -m "MESSAGE"` but remember that the pipeline will also run the checks when you push your changes, possibly preventing you from merging it in a pull request
3. If you've gotten to here and passed the previous tests then you can be pretty confident that your changes meet the repository's code standards. Congratulations!

When you are ready to add your changes to the main repository:

1. Push your changes to the server
  * `git push`
2. Create a pull request using GitHub
3. Wait for a maintainer to review and approve your PR
  * They will likely have questions or suggestions which you will need to address before it is approved
  * If it has been a few weeks and no one has responded, comment with *bump*
4. After receiving approval, you may merge. Hooray!