## Branches

* master- represent the latest development changes for the next release

## Commit Message Format
Each commit message consists of a **type**, an **issue number** and a **subject**
```
<type>(<issue number>): <subject>
```

For example:

>``` feat(#7): Implement some feature ```

>``` fix(#444): Fix navigation overlap ```


Any line of the commit message cannot be longer than 100 characters! This allows the message to be easier
to read on GitHub, as well as in various git tools.

### Revert
If the commit reverts a previous commit, it should begin with `revert: `, followed by the header of the reverted commit. In the body, it should say: `Revert commit <hash>.`, where the hash is the SHA of the commit being reverted.

### Type
Must be one of the following:

* **feat**: A new feature
* **fix**: A bug fix
* **style**: Changes that do not affect the meaning of the code (white-space, formatting, missing
  semi-colons, etc)
* **refactor**: A code change that neither fixes a bug nor adds a feature
* **chore**: Remove some redundant code
* **doc**: Add some documentation

### Issue number

An issue number from GitHub board.

If your commit is not related to any issue (e.g. refactoring, code cleaning, minor bug fixing), use `#000` placeholder.

### Subject
The subject contains a succinct description of the change. The length of the  subject should be in a range from 10 to 10,000 characters

## Workflow

We are using the [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow):
* No direct commits to master are allowed!
* The `master` branch serves as an integration branch for features. 
* Each new feature should be branched off from `master` and should be pushed to the central repository.
* After a task is finished, create a merge request for the feature. 

After merge into `master`, feature branch should be deleted

## Pull requests
### Rebase over merge
When you develop some feature on your own in the feature choose rebase over merge. It keeps the history clean and makes it more readable.

**Note:** You should do force push after local rebase

**Tip:** When there are a lot of conflicts between your branch and trunk, squash you commits before rebasing. It significantly simplifies merge process.

#### Merging pull requests
Use "Squash and Merge" option when merge pull request to the trunk.

#### Commit message
When pull request has more than 1 commit (I bet they do), squashed commit message should look like:
````
feat(#33): Add simple questions API (#444) 
* Add ReactJS to server
* Eat pancake with strawberry jam
* Cover with tests the logic
````
So, to do that you need simplify you regular commit messages to just **subject**
```
Cover with tests the logic
```

#### Fixing requested changes
When you commit changes request in code review, address your changes

**BAD commit message:**
```
Fix comments
```
**GOOD commit message**
```
Cover with tests blablabla
```