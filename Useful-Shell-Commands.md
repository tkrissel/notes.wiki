A case-insensitive search for the string `frotz` recursively within files in the current directory, skipping the Git working directory (.git), empty files, and binary files, and showing the results:

    find . -type d -name ".git" -prune -or -type f -and -not -size 0 -print0 \| xargs -0 grep --binary-files=without-match --ignore-case frotz

Above, the `--binary-files=without-match` long option can be replaced with the `-I` (uppercase "eye") short option and `--ignore-case` can be replaced with the `-i` (lowercase "eye") short option.

A case-insensitive search for the string `frotz` recursively within files in the current directory, skipping the Git working directory (.git), binary files, and empty files, just showing the matching files names:

    find . -type d -name ".git" -prune -or -type f -and -not -size 0 -print0 | xargs -0 grep --binary-files=without-match --files-with-matches --ignore-case frotz    

Above, the `--binary-files=without-match` long option can be replaced with the `-I` (uppercase "eye") short option, `--files-with-matches` can be replaced with the `-l` (lowercase "ell") short option, and `--ignore-case` can be replaced with the `-i` (lowercase "eye") short option.

Recursively display the number of lines of each file in the current directory, followed by the pathname of the file:

    find . -type f -exec wc --lines {} \;

Above, the `--lines` long option can be replaced with the `-l` (lowercase "ell") short option.

Recursively display the pathname of each file in the current directory, followed by the number of lines in the file:

    find . -type d -and -name ".git" -prune -or -type f -and -not -size 0 -exec bash -c "grep --binary-files=without-match --files-with-matches . \"{}\"" \;

Above, the `--binary-files=without-match` long option can be replaced with the `-I` (uppercase "eye") short option and `--files-with-matches` can be replaced with the `-l` (lowercase "ell") short option.

Display the total number of all lines in all files within the current directory, skipping files in the Git working directory (`.git`), zero-length files, and binary files:

    cat $(find . -type d -and -name ".git" -prune -or -type f -and -not -size 0 -exec bash -c "grep --binary-files=without-match --files-with-matches . \"{}\"" \;) | wc --lines

Above, the `--binary-files=without-match` long option can be replaced with the `-I` (uppercase "eye") short option, `--files-with-matches` can be replaced with the `-l` (lowercase "ell") short option, and `--lines` can be replaced with the `-l` (lowercase "ell") short option.

Display the sum of lines changed between two Git commits:

    git diff --numstat hashnnn..hashmmm | awk 'NF==3 {adds+=$1; dels+=$2} END {printf("lines changed: %d\n", adds-dels)}'

Where `hashnnn` and `hashmmm` above are the ranges of commits to check. This will probably have problems with binary files in the commits, since those report "-" for insertions and deletions.

Clone a list of Git repositories, watching out for spaces in repository names:

    while read repo; do escaped_repo=$(sed 's/ /%20/g' <<< $repo); git clone repository-url/$escaped_repo.git; done < repos

Where `repository-url` above is the URL of the Git repository and `repos` is a list of repository names, one per line.