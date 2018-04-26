# GIT

We loosely base our practices on [Git Flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)

***

Each project MUST have two branches from the beginning

- develop
- master

## Develop

> All development work MUST be based on this branch

Feature work must be branched off develop 

Branch naming is very important and SHOULD always be prefixed with a Ticket tracking number (if there is no ticket for your work, go and make one)

```
git checkout -b feature/{ticket name}-{Ticket_Summary}
```

Example

```
git checkout -b feature/JIRA123-Add_contact_form
```

Commits on your feature branch should be as clean as possible. Any mistakes should be corrected and squashed into the original commit that made the mistake. 

Your branch should be kept up to date with develop by rebase and not merges see https://www.atlassian.com/git/tutorials/merging-vs-rebasing

```
git fetch -p
git rebase origin/develop
```
Any branch's with merge commits will not pass code review.

The develop branch should automatically deploy to the internal staging system when new commits are detected.

## Release Branch
Once the internal team are happy with the client's requests for work/bug fixes/etc a release branch can be created from develop

The release name SHOULD be easily identifiable 

e.g. **release/april_w3-First_working_version**

```
git checkout develop
git pull
git checkout -b feature/[date/name/sprintname]-(Summary)
git push --set-upstream origin release/april_w3-First_working_version
```

This branch should be deployed to the release server (see CI docs for more details) and a pull request against **master** should be opened, a summary of any manual work required for the deployment MUST be documented. 

The correct labels should be selected

- Priority
- Status: Review Needed (by Client)
- Type: Enhancement

The Github Comment should cover what work has been done 

![PR Example](https://i.imgur.com/glKHTsa.png)

The branch should get deployed to a staging environment running on near live data. 
