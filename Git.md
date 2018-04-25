# GIT

We loosely base our practice of Git Flow

***

Each project MUST have two branches from the beginning

- develop
- master

## Develop

All development work MUST be based on this branch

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
Any branchs with merge commits will not pass code review.


