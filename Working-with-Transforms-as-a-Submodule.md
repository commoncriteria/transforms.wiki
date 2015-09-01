# Transforms

### Adding the Transforms project as a Submodule
This project is meant to be used as a submodule to other CC projects. 
Run the following commands in the project directory where you want the _transforms_ submodule to be created.

```
git submodule add https://github.com/commoncriteria/transforms.git
git add transforms
git commit -m "Added the Transforms submodule to the project"
git push
```

### Pull the latest upstream transforms changes

To pull the latest upstream changes from the transform project run the following command from the top level directory of the git project containing the transforms submodule.
```
git submodule update --remote transforms
```
>**Note:** This command will put your transforms directory in a detached HEAD state. 
If you plan on making changes to the transforms project from this directory you will first need to checkout a branch by running 
```git checkout master```

### Pulling the latest transforms version committed to your project
The below command will make sure you have the latest version of the transforms repository that has been committed to your project.
```
git submodule update
```
>**Note:** This command will put your transforms directory in a detached HEAD state. 
If you plan on making changes to the transforms project from this directory you will first need to checkout a branch by running 
```git checkout master```

### Make changes to a submodule
Within the submodule directory run the following command
```
git checkout master
git submodule update --remote --merge
```
Make changes like normal to the submodule files and then commit the changes.

### Pushing new updates to transforms submodule when in a parent project
Run inside the parent project.

```
git push --recurse-submodules=on-demand
```

These commands were adapted from the
[git-scm book](https://git-scm.com/book/en/v2/Git-Tools-Submodules).