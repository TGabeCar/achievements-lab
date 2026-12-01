# gh CLI cheat sheet

## Auth

```bash
gh auth status
gh auth refresh -s user
```

## Repos

```bash
gh repo create NAME --public --source . --push
gh repo edit --add-topic TOPIC
```

## Issues

```bash
gh issue create -t TITLE -b BODY
gh issue close N
```

## Pull requests

```bash
gh pr create -B main -H BRANCH
gh pr merge BRANCH --merge --delete-branch
```

## Releases

```bash
gh release create v1.0.0 --notes NOTES
```

## Actions

```bash
gh run list -L5
gh run watch ID --exit-status
```

## Search

```bash
gh search repos QUERY --sort stars
```

## API

```bash
gh api user --jq .login
gh api graphql -f query=...
```

## Labels

```bash
gh label create NAME --color HEX
```

## Discussions

```bash
Use GraphQL: addDiscussionComment, markDiscussionCommentAsAnswer
```
