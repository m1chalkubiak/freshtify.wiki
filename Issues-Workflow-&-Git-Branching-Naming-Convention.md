1. Every change in the application should be associated with an issue in the project GitHub.
2. Small subtasks, with different issue numbers, can be grouped under a single feature branch. However, the feature must be its own separate issue and linked to the subtasks with the syntax in the wiki link below. The branch name must use the number given to the feature issue.
3. Every commit message should be prepended by the branch name. Such as:
```
#ISSUE_NUMBER - Commit message
```

In general, we divide issues into two types features and bugs. They should be tagged with the appropriate tags and their branches should be named in the following convention.

```
feature/#ISSUE_NUMBER-NAME_OF_FEATURE

fix/#ISSUE_NUMBER-SHORT_NAME_OR_DESCRIPTION
```
We should always use lowercase and possibly short names and use squash for merging branches.