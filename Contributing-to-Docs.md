## Structure

The guides are organized first by language, then by platform. Each platform directory contains a set of markdown files, one for each main section in the guide.

    .
    ├── {language}
    │   └── {platform}
    │   │   └── {section}
    │   └── common
    │       └── {section}
    ├── .gitignore
    ├── tokens.json
    └── README.md

For example, `/en/ios/` contains all of sections for the iOS guide in English. You'll notice a `common` folder in each language. This folder contains content that is shared amongst all of the platforms. That helps us avoid duplicating content unnecessarily.

## Single Commit Per Pull Request
In order to keep the git commit history readable, we ask that you squash your commits down to a single commit before submitting a pull request.

You can use `git rebase`. To squash three commits into one, do the following:

    $ git rebase -i HEAD~3

Running this command gives you a list of commits in your text editor. Replace "pick" with "squash" next to the commits you want to squash into the commit before it. You will then be able to edit the message for the resulting commit.

If you've already pushed commits to GitHub, and then squashed them locally, you will have to force the push to your branch.

    $ git push origin branch-name --force

If you only want to modify your last commit message, it's very simple:

    $ git commit --amend

### See also:
[Git Book Chapter 7.6: Git Tools - Rewriting History](http://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)