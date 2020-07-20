# git plugin aliases

| Alias                | Command                                                                                                                          |
|:---------------------|:---------------------------------------------------------------------------------------------------------------------------------|
| g                    | git                                                                                                                              |
| **ga**                   | git add                                                                                                                          |
| **gaa**                  | git add --all                                                                                                                    |
| gb                   | git branch                                                                                                                       |
| _gbd_                  | git branch -d                                                                                                                    |
| gbD                  | git branch -D                                                                                                                    |
| gc                   | git commit -v                                                                                                                    |
| **gc!**                  | git commit -v --amend                                                                                                            |
| _gcn!_                 | git commit -v --no-edit --amend                                                                                                  |
| gca!                 | git commit -v -a --amend                                                                                                         |
| _gcan!_                | git commit -v -a --no-edit --amend                                                                                               |
| **gcam**                 | git commit -a -m                                                                                                                 |
| **gcb**                  | git checkout -b                                                                                                                  |
| gcf                  | git config --list                                                                                                                |
| **gcm**                  | git checkout master                                                                                                              |
| **gcmsg**                | git commit -m                                                                                                                    |
| **gco**                  | git checkout                                                                                                                     |
| _gcp_                  | git cherry-pick                                                                                                                  |
| gcpa                 | git cherry-pick --abort                                                                                                          |
| gcpc                 | git cherry-pick --continue                                                                                                       |
| gf                   | git fetch                                                                                                                        |
| _gfa_                  | git fetch --all --prune                                                                                                          |
| **gpsup**                | git push --set-upstream origin $(current_branch)                                                                        |
| **gl**                   | git pull                                                                                                                         |
| **glg**                  | git log --stat                                                                                                                   |
| _glgp_                 | git log --stat -p                                                                                                                |
| glgg                 | git log --graph                                                                                                                  |
| glo                  | git log --oneline --decorate                                                                                                     |
| glol                 | git log --graph --pretty='%Cred%h%Creset -%C(auto)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset'                           |
| glols                | git log --graph --pretty='%Cred%h%Creset -%C(auto)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --stat                    |
| gm                   | git merge                                                                                                                        |
| **gp**                   | git push                                                                                                                         |
| _gpd_                  | git push --dry-run                                                                                                               |
| _gpf_                  | git push --force-with-lease                                                                                                      |
| **gpf!**                 | git push --force                                                                                                                 |
| **grb**                  | git rebase                                                                                                                       |
| **grba**                 | git rebase --abort                                                                                                               |
| **grbc**                 | git rebase --continue                                                                                                            |
| grbi                 | git rebase -i                                                                                                                    |
| **grbm**                 | git rebase master                                                                                                                |
| **grbs**                 | git rebase --skip                                                                                                                |
| _grh_                  | git reset                                                                                                                        |
| grhh                 | git reset --hard                                                                                                                 |
| _gru_                  | git reset --                                                                                                                     |
| _gsh_                  | git show                                                                                                                         |
| _gsps_                 | git show --pretty=short --show-signature                                                                                         |
| gss                  | git status -s                                                                                                                    |
| **gst**                  | git status                                                                                                                       |
| _gsta_                 | git stash push                                                                                                                   |
| _gstaa_                | git stash apply                                                                                                                                                                                                                                |
| _gstd_                 | git stash drop                                                                                                                   |
| _gstl_                 | git stash list                                                                                                                   |
| _gstp_                 | git stash pop                                                                                                                    |
| _gsts_                 | git stash show --text                                                                                                            |
| _gstu_                 | git stash --include-untracked                                                                                                                                                                                                              |