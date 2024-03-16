In this example, we'll merge files in an older `old-repo` Git repository with the files in a newer `new-repo` Git repository.

Clone the two repositories to be merged in separate directories named `old` and `new`:

    git clone old-url/old-repo.git old
    git clone new-url/new-repo.git new

Were `old-url` is the `old-repo` Git repository URL and `new-url` is the `new-repo` Git repository URL.

Set the desired branches in each cloned repository:

    cd old
    git checkout old-branch
    cd ../new
    git checkout new-branch

Where `old-branch` is the name of the branch to use in the older Git repository and `new-branch` is the name of the branch to use in the newer Git repository.

Assuming we're still in the `new` directory, add a remote that references the older repository, fetch the contents of that remote, and merge the `old-branch` branch contents:

    git remote add old ../old/.git
    git fetch old
    git merge old/`old-branch`

From here, it may be best to use a visual Git merge tool that you've already configured to resolve any merge conflicts:

    git mergetool
 