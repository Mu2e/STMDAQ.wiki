Welcome to the STMDAQ wiki!

## Getting Started
1. Fork this repository ('Fork' button in top right)

2. `git clone` your fork and `cd` to it:
```bash
git clone git@github.com:<your username>/STMDAQ.git
cd STMDAQ
```

3. Add the main repository as a remote:
```bash
git remote add mu2e git@github.com:mu2e/STMDAQ.git

```
Not working? SSH authentication problems? See [here.](https://help.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

## Making changes
1. In your local clone of your fork, create a new branch off master.
```bash
cd STMDAQ
git checkout -b my-feature master

# 'publish' your branch
git push -u origin my-feature
```

2. Make changes, commits, etc...
```bash
# add files you wish to commit
git add <files>

# when you're ready to commit changes
git commit -m "<commit message>"

# make sure your changes are pushed to your fork
git push
```

3. Open a Pull Request from your fork branch to the Mu2e/STMDAQ master branch [here.](https://github.com/Mu2e/STMDAQ/compare)

4. PR merged? Great - **however, don't reuse the same branch!** Do this and start over from step 1.
```bash
git checkout master

# bring your fork up-to-date with mu2e/master
git pull mu2e master

# go back to step one
```

_This workflow is based on the workflow at the [mu2e wiki.](https://mu2ewiki.fnal.gov/wiki/GitHubWorkflow)._