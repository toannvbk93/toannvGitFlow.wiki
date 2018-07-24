# Git flow:

**Prepare**
1. Clone repository to local
$ git clone [URL of repository]
2. Enter the directory created by clone command
$ cd [created directory]

**Develop**

1. Sync local's dev branch with upstream's dev branch.
$ git checkout dev
$ git pull origin dev

2. Create new branch to do task from dev branch on local. Name of branch should be number of that issue.(For example: issue-32-name-of-issue)
$ git checkout dev 
$ git checkout -b issue-number-name

3. Do your task (Freedomly create multiple commits).

4. After done your task
$ git add -A 
$ git commit -m "Issue number name of task"
$ git pull origin dev 

5. If conflict
- Fix conflict before push
- Go back to step 4

6. Push to origin
$ git push origin issue-number-name

**Note:**
- The commit creator and the PR creator should overlap
Check local account git
$ git config --global --list
Change author
$ git config --global user.name "Name of author"
$ git config --global user.email author@email.com
- Update other banch
$ git fetch
Or
$ git pull