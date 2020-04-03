# Auto Tools

[Auto tools](https://github.com/nextools/metarepo/tree/master/packages/auto#example) is a monorepo management toolset, which helps with the following tasks:
* decide what release type should be applied to which package
* find and bump cross-package dependencies
* run user tasks for releasing packages
* publish releasing packages to the registry
* post results to slack, telegram, github

Auto parses commit messages to decide which packages should be released. Therefore commit messages have to be in certain shape
```txt
<prefix> <pkg1[, pkg2]>: <commit message>
```
> `prefix` is any string token defined in Auto config.  
> `pkg1` is a package name 
For example:
```txt
minor my-package: add new feature
```

## Commit
```sh
yarn start commit
```

## Publish
```sh
yarn start publish
```

## Publish to local registry
```sh
yarn start testPublish
```

## Run local Npm registry
```sh
yarn start runNpm
```

## Run Git Lfs proxy
```sh
yarn start runLfs
```