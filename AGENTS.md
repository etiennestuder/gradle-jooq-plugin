# GitHub identity

This section applies only on the maintainer's machine, where a hook checks each
`gh` command. Contributors can ignore it.

* Pull requests, comments, and reviews written by an agent are posted from the
  agent's own GitHub account. Everything else, including issues, merges, and all
  `git` operations, uses the maintainer's account. Seeing different logins is
  intended.
* The hook refuses `gh` commands it cannot read in full. Run each `gh` command
  directly and on its own, with literal arguments, not inside `$(…)`, `xargs`, or
  `sh -c`. In `gh api graphql`, write the values into a single-quoted query
  instead of using variables.
* The hook cannot see `gh` calls inside scripts, so do not create pull requests,
  comments, or reviews from a script.
