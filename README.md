# new-project

## Set up new GitHub repository for 'new-project' tutorial.

1. Make sure the default branch name is 'main'.
```
git config init.defaultBranch main
```
Otherwise set default branch name. 
```
git config --global init.defaultBranch main
```

2. Create new directory in your coding environment.
```
mkdir new-project
```
3. Change directory to the 'new-project' one.
```
cd  new-project
```
4. Init 'new-project' Git repository.
```
git init
```
5. Create README file to describe the project.
```
touch README.md"
```
6. Add initial description to the README file.
```
echo "# new-project." > README.md
```
7. Add README.md file to the staging area.
```
git add .
```
8. Commit the staged files.
```
git commit -am "init"
```
9. Create new branch called 'development'.
```
git checkout -b feature/development
```
10. Your new repository is ready.
 
