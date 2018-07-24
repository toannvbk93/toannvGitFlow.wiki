# Git flow:

**Prepare**
## 1. Clone repository to local
`$ git clone [URL of repository]` <br/>
## 2. Enter the directory created by clone command
`$ cd [created directory]`

**Develop**

## 1. Sync local's dev branch with upstream's dev branch.
`$ git checkout dev`<br/>
`$ git pull origin dev`

## 2. Create new branch to do task from dev branch on local. Name of branch should be number of that issue.(For example: issue-32-name-of-issue)<br/>
`$ git checkout dev` <br/>
`$ git checkout -b issue-number-name`<br/>

## 3. Do your task (Freedomly create multiple commits).

## 4. After done your task
`$ git add -A `<br/>
`$ git commit -m "Issue number name of task"`<br/>
`$ git pull origin dev `<br/>

## 5. If conflict<br/>
`- Fix conflict before push`<br/>
`- Go back to step 4`<br/>

## 6. Push to origin
`$ git push origin issue-number-name`<br/>

**Note:**
### - The commit creator and the PR creator should overlap
### Check local account git
`$ git config --global --list`<br/>
### Change author
`$ git config --global user.name "Name of author"`<br/>
`$ git config --global user.email author@email.com`<br/>
### - Update other banch
`$ git fetch`<br/>
### Or
`$ git pull`<br/>

### - If want reset commit
#### + Check commit log:
`$ git log --oneline`
#### + Copy name commit
#### + Reset commit:
`$ git reset --hard name_commit `

**Work with submodule**<br />
`$ git submodule init`<br />
`$ git submodule update`<br />
### - If can not clone submodule
#### + Check sshkey