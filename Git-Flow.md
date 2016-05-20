This guide assumes you already have `git-flow` installed. If not, install it: `brew install git-flow`.

#### 1. Make sure Git Flow is initialized for the repo
- running `git flow init` will tell you if it's already initialized
```
[Thu Jun 04 @11:44:07] mk_develop (develop)$ git flow init
Already initialized for gitflow.
To force reinitialization, use: git flow init -f
```
- if Git Flow is not initialized, run `git pull` and `git checkout develop` and `git checkout master`. This makes sure Git Flow has the necessary local copies of the branches

- then run `git flow init -d` which initializes the repo with default options

#### 2. Choose the correct starting branch
- in Client apps, it should be `develop`
- in Sellect or Sellect external gems, it should be the stable branch of the release, like `2-2-stable`
- ***Important:*** make sure you run `git checkout {starting-branch}` and `git pull` to make sure you have the most recent updates of the starting branch
- ***Important:*** Never base feature branches off of `deploy` or `edge` branches. These branches are never merged down

#### 3. Start your feature branch with Git Flow
- `git flow feature start make-this-awesome {starting-branch}`
- if you don't specify `{starting-branch}`, Git Flow will branch your feature off of `develop`

```
[Thu Jun 04 @11:44:16] mk_develop (develop)$ git flow feature start make-this-awesome
Switched to a new branch 'feature/make-this-awesome'

Summary of actions:
- A new branch 'feature/make-this-awesome' was created, based on 'develop'
- You are now on branch 'feature/make-this-awesome'

...

[Thu Jun 04 @11:58:13] mk_develop (feature/make-this-awesome)$ 
```
- ***Important:*** make sure you confirm that your branch was based off of the branch you are expecting:
`A new branch 'feature/make-this-awesome' was created, based on 'develop'`
- unless you are just testing something out, it is probably best to run `git flow feature publish make-this-awesome` to make sure you can push the branch to Github

#### 4. Do that programmer stuff
- Make good choices.

#### 5. Review your work whether with `git diff` or GitHubforMac
- No excuses for syntax errors

#### 6. Commit 
See the [[Commits]] page for best practices
```
[Thu Jun 04 @12:31:42] mk_develop (feature/deploy)$ git commit -m 'made this awesome feature even more awesome'
```
#### 7. Push your `feature/make-this-awesome` up to Github.
```
[Thu Jun 04 @12:31:42] mk_develop (feature/deploy)$ git push
```

#### 8. Deploy to beta so you can review it
- if you're working in a Client app, checkout the `deploy` or `feature/deploy` branch and merge your changes into this branch
- If you're working on Sellect or Sellect gems, merge your changes into the `edge` branch of the release you're working off of, e.g. `2-2-edge` when you're working off of `2-2-stable`
```
[Thu Jun 04 @12:31:22] mk_develop (feature/make-this-awesome)$ git checkout feature/deploy
Switched to branch 'feature/deploy'
Your branch is up-to-date with 'origin/feature/deploy'.
```
- make sure you pull again to make sure you have the latest from the deploy branch
```
[Thu Jun 04 @12:31:28] mk_develop (feature/deploy)$ git pull
Already up-to-date.
```
- merge in the changes from your feature
```
[Thu Jun 04 @12:31:31] mk_develop (feature/deploy)$ git merge feature/make-this-awesome 
Auto-merging app/views/shop/_categories.mobile.haml
Merge made by the 'recursive' strategy.
 app/concerns/controllers/shop_categories_concern.rb   |  3 ++-
...
```
- push up your changes
```
[Thu Jun 04 @12:31:42] mk_develop (feature/deploy)$ git push
...
To git@github.com:kingandpartners/mary_katrantzou.git
   ae7c2b0..8ca71ce  feature/deploy -> feature/deploy
[Thu Jun 04 @12:31:52] mk_develop (feature/deploy)$ 
```
- finally, deploy to beta
```
[Thu Jun 04 @12:31:52] mk_develop (feature/deploy)$ wd -t beta deploy
```

#### 10. Go ahead and make the Pull Request for your feature branch
See the [[ Pull Requests]] page for best practices

#### 11. If it looks good on beta, let someone else know to review
- comment on the Github issue if there is one (or make one if not)
- reference your PR with a link in the comment 
- assign to an account manager/designer to review

#### 12. Follow up
- look out for comments and address any issues

### Remember
- No Git-fu... don't run git commands if you don't know what you are doing (Ask someone if you need help).
- Never merge or commit into `develop` or `master` branches unless otherwise instructed to.

