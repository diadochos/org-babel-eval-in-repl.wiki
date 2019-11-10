### Deployment
The deployment process is managed by using Cask.

#### Updating MELPA (latest)
1. `brew install cask` (with Homebrew or Linuxbrew)
1. Update version in the source code ([example](https://github.com/diadochos/org-babel-eval-in-repl/commit/bfa72c582ac1531ad42aba23e2b1267ab68e31f6#diff-12a669bb0b05f3beb48bed4c141dfc00)).
1. Run `cask package` to generate the distribution files under `/dist`.
1. Commit the updated files to the `development` branch.
1. Merge the `development` branch into the `master` branch.

#### Updating MELPA (stable)
1. Add a version tag on the master branch.