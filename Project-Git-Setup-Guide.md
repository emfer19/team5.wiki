# Developer's Guide to This Project 
This guide will serve as a how-to for the basic process of contributing to team5 project.

## Starting Up

**If you prefer to read the detailed GitHub guide on forks, see [here](https://help.github.com/articles/working-with-forks/)**

#### Pre-Requisite

1. Install [Git](https://git-scm.com/)

#### Forking the Project

1. Navigate to the main repository (repo): <http://git.cs.slu.edu/courses/spring19/csci_3300_5300/team5>
2. Click the "Fork" button in the upper right hand corner of the screen.
3. Select a namespace to fork the project (should be your name by default)
3. Once the repo has been forked, you will be taken to your local copy at <http://git.cs.slu.edu/[YOURUSERNAME]/team5>

#### Cloning Your Fork

1. Open a Terminal/ Command Line / Bash Shell and navigate to the desired directory for storing the project.
2. Clone using the following command:

```shell
$ git clone git@git.cs.slu.edu:[YOURUSERNAME]/team5.git
```

You will then have a local copy of the project

#### Setting Upstream

1. Change into the new directory ('cd team5')
2. Add a remote to the original repo:

```shell
$ git remote add upstream git@git.cs.slu.edu:courses/spring19/csci_3300_5300/team5.git
```

## Starting Work

#### Getting Updates

Before creating a new branch, do the following:

1. Make sure you are on the `develop` branch

```shell
$ git status
On branch develop
Your branch is up-to-date with 'origin/develop'
```

If not currently on develop, make any necessary commits and then checkout the `develop` branch

```shell
$ git checkout develop
```

2. Do a pull with rebase against `upstream`
```shell
$ git pull --rebase upstream develop
```

This pulls in the most recent changes on the official develop branch, without a commit to your local repo.

3. Push the updated develop branch to your GitHub fork
```shell
$git push origin develop
```

#### Create a Branch

Before beginning work, you need to create a new branch specific to the issue or feature you are addressing. To keep naming consistent, pick from one of the following:

`feature/xxx`
`fix/xxx`
`release/xxx`
`hotfix/xxx`

where xxx is a short descriptor of the issue the branch addresses.

1. Create and switch to your new branch

```shell
$ git checkout -b [new_branch_name]
```

2. Push new branch to GitHub

```shell
$ git push origin [new_branch_name]
```

**For more info on the strategy for branch management please refer to [this](https://nvie.com/posts/a-successful-git-branching-model/).**


#### Make Your Changes

1. Make the desired changes, always making sure to work only on the branch you have created, and never directly on the `develop` branch. 

2. Use `git status` to see unstaged files.

3. Add the files you wish to update using `git add path/to/desiredfile.txt` or use `git add --all` to add all unstaged files

4. Commit your edits using `git commit -m "Your short message here"`. 

5. If needed, squash your commits: 

```shell
$ git log					//to show all recent commits
$ git rebase -i HEAD~3		//to combine the previous 3 commits
```

Use `pick` for the desired commit, squash for the rest. Then modify the commit description.

6. Push your changes to GitHub

```shell
$ git push origin [branch_name]
```