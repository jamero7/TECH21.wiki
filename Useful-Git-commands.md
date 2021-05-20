The terminal on a Linux or Windows device allows users to apply commands. These commands can be Node.js commands, like the ones used in this project, but can also be Github commands. These Git commands help you to get more out of Github. Here are my top five of the Git commands I find most useful:

1. **Show helpful guides that come with Git**

The following command can wil give almost every Git command possible. So if you are not sure how to get something done, you can always use this to find the right command

`git help -g`

***

2. **List of all files changed in a commit**

Because a commit should exist of minor changes, not all files will be changed with every commit. This Git command allows you to see which files did actually change in a commit. 

`git diff-tree --no-commit-id --name-only -r <commit-ish>`

***

3. **Revert: Undo a commit by creating a new commit**

When a commit is not the way you would like it to be, there is a way to revert this. This is done by the following command

`git revert <commit-ish>`

***

4. **Reword the previous commit message**

Working in a collaborative project is great when the communication is done right. Every commit should have a message which states the changes that were made in this commit. It should be as descriptive as possible so when you are not happy with the message you put up before you can always change it with this command.

`git commit -v --amend`

***

5. Restore deleted file.

Once you have committed a file it is save in Github. When you accidentally delete this file you can always restore it by using the the Git command below.

`git checkout <deleting_commit> -- <file_path>`

> ### Sources
> GitHub (n.d.). _tips_. Consulted on May 20 2021, from https://github.com/git-tips/tips.