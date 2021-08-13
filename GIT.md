# GIT

## Submodules

### Create Submodule

Change to the directory of your main project that will link to a repository 
and then perform the following steps using git.

1. `git submodule add <url of link repository>`
1. `git submodule init`
1. `git submodule update`

### Update Submodule

The following command will fetch any updates to the submodule from the 
remote repository, merge them and check out the latest revisions made 
to the submodule.

1. `git submodule update --remote --merge`

### Clone Submodule

1. `git clone <url of repository> --recursive`

If you forget to clone using the --recursive flag then you can see the
following stack exchange post: [https://stackoverflow.com/questions/11358082/empty-git-submodule-folder-when-repo-cloned](https://stackoverflow.com/questions/11358082/empty-git-submodule-folder-when-repo-cloned)


### Delete Submodule

1. `git submodule deinit <path_to_submodule>`
1. `git rm <path_to_submodule>`
1. `git commit-m "Removed submodule"`
1. `rm -rf .git/modules/<path_to_submodule>`

***

[https://stackoverflow.com/questions/36554810/how-to-link-folder-from-a-git-repo-to-another-repo](https://stackoverflow.com/questions/36554810/how-to-link-folder-from-a-git-repo-to-another-repo)


