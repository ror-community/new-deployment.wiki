## Rolling back to a previous release

### Production
Production ror-api Docker images are tagged with the release version, so it's possible to revert to a previous release by manually triggering a Terraform run that pulls a Docker image with a pervious release tag.

1. In https://github.com/ror-community/new-deployment/blob/master/ror/services/api/_ror-api.auto.tfvars, revert ```sha``` and ```version``` to the values that correspond to a previous release
2. Commit and push the changes to new-deployment/master
3. Merge to master triggers a Terraform run that deploys a new container to ECS, using the Docker image corresponding to the release tag  per https://github.com/ror-community/new-deployment/blob/d730bd9af44f93a3c28d0b5adb47b6ec6f30be0b/ror/services/api/main.tf
4. In Github, [revert the PR merge to ror-api/master](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/reverting-a-pull-request) 
5. In Github [delete the published release](https://docs.github.com/en/enterprise-server@3.1/repositories/releasing-projects-on-github/managing-releases-in-a-repository#deleting-a-release) (note that this does not delete the release tag) 
5. From your local machine, delete the release tag manually ```git push --delete origin [tag]```

### Dev/staging
Dev and staging ror-api Docker images are NOT tagged with a release version; they are tagged as "dev" and "staging" and are replaced on each deployment. As a result, it's only possible to revert to a previous version by making code changes and merging them to trigger a new deployment.

