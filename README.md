# .github

This repository is GitHub's default-supplier for the whole Bespok3d organisation. It holds no code.

Two things live here:

| Path | What GitHub does with it |
| --- | --- |
| `profile/README.md` | rendered as the organisation's front page at [github.com/Bespok3d](https://github.com/Bespok3d) |
| `SECURITY.md`, `CODE_OF_CONDUCT.md`, `SUPPORT.md` | used by every Bespok3d repository that does not carry its own copy |

The fallback is per file. A repository with its own `SECURITY.md` keeps it and still inherits the
code of conduct from here. Nothing is copied into the other repositories: GitHub reads this one live.

Issue templates are deliberately not defaulted here. Every Bespok3d repository already carries its
own, and a default set would only ever apply to a repository that has none.
