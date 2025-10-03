# XBOX Game List

This is a set of files with XBOX Games and lots of info, extracted form their website.

## Tools needed

For filtering and comparing I'm using:

- [jq](https://jqlang.org/)
- [jd](https://github.com/josephburnett/jd) (JSON diff and patch)

## Filtering

This shows how to list all games by subscription.

### Ultimate

```zsh
cat xbox.json | jq '[.[]|select(.allgames=="true").title]'
```

### Premium

```zsh
cat xbox.json | jq '[.[]|select(.allgamespremium=="true").title]
```

### Essential

```zsh
cat xbox.json | jq '[.[]|select(.allgamesessential=="true").title]
```

## Diffs

For example, games in Ultimate not present in Premium:

```zsh
jd -set <(cat xbox.json | jq '[.[]|select(.allgames=="true").title]') <(cat xbox.json | jq '[.[]|select(.allgamespremium=="true").title]') | grep -e '^-' | sed -e 's/^- //' | sort
```
