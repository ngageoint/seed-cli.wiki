To perform a release of Seed CLI, we generally have a tight coupling between the code in this repo and the associated seed-common repo. The best practice to ensure everything is in sync is as follows:

- First verify all Travis CI builds are passing properly for both repos: http://travis-ci.org/ngageoint/seed-common http://travis-ci.org/ngageoint/seed-cli
- Tag the seed-common repo with the new target release version (using appropriate semver numeral bump): https://github.com/ngageoint/seed-common/releases/new
- This will launch a new build of Seed Common in Gitlab. Track that here: https://gitlab.com/ngageoint/seed-common/pipelines
- Once that build is complete and the image is pushed (it should be of the form geoint/seed-common:TAG), we can create a tag of the _exact_ same version in the Seed CLI repo:
https://github.com/ngageoint/seed-cli/releases/new
- As long as the tags are consistently named between the common and CLI repos, the release tag build should complete successfully here: 
https://gitlab.com/ngageoint/seed-cli/pipelines
