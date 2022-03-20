Welcome to the udonarium wiki!

## How to publish
```
git checkout release

git cherry-pick <commit to be deployed>

npm install

ng build --prod

ngh --dir=dist/udonarium
```