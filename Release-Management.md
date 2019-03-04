# lshift method

lshift, who formerly stewarded Cloverage development, uses an in-house password. Other people with access to the [cloverage group on clojars][group] can also use this to cut releases, if they're OK with not signing them:

```
CLOJARS_USERNAME=... CLOJARS_PASSWORD=... lein release
```

This command should be run in both the `cloverage` and `lein-cloverage` folders.

[group]: https://clojars.org/groups/cloverage