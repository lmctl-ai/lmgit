# AGENTS.md — lmgit

lmgit is a Go lmcode host that exposes Git (typed repositories, commits, branches, status) to LMScript. It drives the `git` binary over argv with prompts, color and pagers disabled; no Git code is linked. Upstream git is referenced only through `git.lock`.

## Relationships

```repo-map
repo: lmctl-ai/lmgit
depends_on: lmctl-ai/lmcode-go
supersedes: lmctl-ai/lmgitcli
```

## Start here

Read `durable-memory/index.md` first, then only the chapters relevant to your task.

## Build and test

```sh
scripts/sync-git.sh      # fetch the pinned git checkout (reference only)
go build -o build/lmgit .
./test.sh                # build, schema parity, examples against a fake git, refusal tests
```

`test.sh` needs a compatible `lmscript` compiler (see `scripts/select-compiler.sh`). Git >= 2.20 is required at run time.

## Rules

- Keep the schema (`schema/lmgit.dsl.json`) and the host in parity; `test.sh` checks it.
- Never add code that prompts, pages or writes outside the target repository.
- No secrets, tokens or transcripts in the repository.
- Do not change `.github/` workflows or lock files unless the task is about them.
- Update the relevant `durable-memory/` chapter when behavior or status changes.
