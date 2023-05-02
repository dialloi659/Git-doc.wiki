## Add create new repo 
Commands below create new repo
```console
git init
git add README.md
git commit -m "first commit"
git branch -M master
git remote add origin https://github.com/dialloi659/MyRepoName.git
git push -u origin master
```

## Push an existing repository from the command line
`git remote add origin https://github.com/dialloi659/Git-doc.git`
`git branch -M master`
`git push -u origin master`

## Draft
## Create local and remote branch----
### create new branch and move in
`git checkout -b my_new_branch`
### create remote branch
`git push -u origin my_new_branch`

## Add tracking local to remote branch
`git branch --set-upstream-to=origin/remote_branch local_branch`


## Show all branch------------
`git branch -a`

## Delete local branch
`git branch -d branch_to_delete_name`

## Delete remote branch 
`git push origin --delete branch_to_delete`