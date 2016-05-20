#### Use EditorConfig
- http://editorconfig.org/ install plugin for your editor of choice
- create `.editorconfig` file in your user root directory 
- copy https://gist.github.com/kilgore5/52a85be2f536916421ae

#### Review your work with `git diff` or GitHubforMac BEFORE you commit
- look out for syntax errors, whitespace errors, debuggers, etc
- no reason for any of these mistakes to be committed

#### Review the `.gitignore` file to make sure you are not committing .sql or images or other files that are not necessary

#### Commits should be granular. 
- If you are addressing multiple issues in one commit, most likely it should be broken into multiple commits. Each commit should reference an issue, i.e. `closes #123`. 
- If you are fixing something across another repository the same can be used but is slightly different, i.e. `kingandpartners/botkier#123`