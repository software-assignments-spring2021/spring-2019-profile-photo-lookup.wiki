## Working with Branches

### Pull Latest Code from Repository
`git pull`

### Create and Checkout to Branch
`git checkout -b [branch_name]`

[branch_name] should follow the format: user-story/[issue_number]/[task] <br>
Example: `git checkout -b user-story/9/create_upload_button`

### Commit Changes(with GUI)
`git gui` <br>
wait for the interface shows up, then
1. click on files under "Unstaged Changes" that you want to commit
   - you should see the files you intend to commit under "Staged Changes (Will Commit)"
2. write commit message in the following format: "implement [task description] from user story #[issue_num]"
   - Example: "Implementing upload button from user story #9"
3. press "commit" button and wait for interface to close

### Commit Changes(Command Line)
If you don't want to use the GUI, then you can do:

`git add [file_name]` to add a specific file OR use <br>
`git add .` to add all changed files in current directory and its children-directories <br> 

`git commit -m "insert-commit-message-here"`

### Push Changes to Repository
`git push origin [branch_name]`

Example: `git push origin user-story/9/create_upload_button`

