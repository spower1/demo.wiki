Welcome to the demo wiki!
Learing git at FVI. simply awesome!
Randy Ferrer randfer@gmail.com




Some sample commands

    git log --oneline --decorate

    git log --oneline --decorate --all --graph
    git checkout - if you want to reset from repo
    
    git add -A - Any new/modified/deleted files will be added to staging area

    git add .
    git add --ignore-removal . (stage new/modified files)
    git add -u  stage modifiled and deleted files only
    git diff --staged
    git reset  - reset from staging repo (local)
    git branch - list all available branches in local repo


    git checkout -b adding-b 
Switched to a new branch 'adding-b'

   git branch test-branch

   $ git status
   On branch adding-b
   nothing to commit, working tree clean
    

$ git branch -v
* adding-b    20bf2e5 sample file
  master      20bf2e5 [ahead 3] sample file
  test-branch 20bf2e5 sample file



merges you need to be in the branch merging to

   git merge adding-b
   merge adding-b branch into working branch

  git branch -d adding-b


    

https://services.github.com/kit/downloads/github-git-cheat-sheet.pdf
https://github.com/kentcdodds/cross-env


https://github.com/randyf99

    git push -u
    git push --set-upstream origin experiment-branch

https://services.github.com/kit/downloads/github-git-cheat-sheet.pdf



