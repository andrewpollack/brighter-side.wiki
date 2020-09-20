# Git
We used Git for code version control. Let's get started with getting connected!

## Setup
Once you've got Git installed on your machine, cloning the repository is as simple as issuing the following command:
- `https://github.com/andrewpollack/brighter-side.git`

## Branches
Key to development are branches. Branches allow people to work on different codebases without fear of clobbering.  Indeed, there is a good chance that the `master` branch will look a little different from any feature branches being developed. Until a feature is thoroughly tested, we choose to work on separate feature branches. If you want to work on a feature, then issue the following commands from within the repository:
1. `git pull`
2. `git checkout {development-branch-name}`
This ensures you have the latest version of development, and from here, you can implement the features you wish, and push to the `development` branch! After testing and discussion, we can push it into the main `master` branch.
