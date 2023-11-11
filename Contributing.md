Before pushing some code into the **main** branch. You need to **fork** the repository. Now a copy of the repository will be available at **username/Tinker**. You need to clone this repository or change remote URL and create a new **branch** from **main** branch.

```sh
$ git checkout -b "dev" origin/main
```
Make changes in the **dev** branch for example and commit them. Once done push into your repository where you have forked and create a pull request. 

For changing remote URL

```sh
$ git remote remove origin
$ git remote add origin git@github.com:username/Tinker.git
```

To check if changes has took place

```sh
$ git remote -v
```

To be safe **always** update the repository before commiting any new changes.

```sh
$ git pull origin master
```