This is a Blood workspace; `workspace.blood` lists its packages.

- Run `blood check && blood test` after every edit. CI runs the same command.
- `blood guide` covers the language, `blood guide std` the standard library, `blood guide list` every topic.
- Read `docs/design.md` before changing how the game behaves, and change it in the same pull request.
- `dungeon/` is the game's rules. It keeps `caps: []`: the same starting number and actions must always give the same game.
- Everything here is public. Put no secret, email address, host name or home path in code, commits or docs.
