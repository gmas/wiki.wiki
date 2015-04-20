**submodules**  
```shell
# add submodule
git submodule add https://github.com/gmas/repon_name repo_name
  
# checking out  
git submodule init  
git submodule update
```

### Search commits
```shell
#searches code for _STRING_
git log -S _STRING_ [-p]
# add -p to see patches
```

### Release procedure
1. draft new release. target master, save as draft.
1. merge develop into master, push to master. CI runs specs but does not deploy
1. publish release draft if tests passed
1. merge release into production. CI pushes code to production environment, migrations run
    1. ssh into production workers, run one-off tasks