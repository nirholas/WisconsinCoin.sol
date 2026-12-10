# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

WisconsinCoin (WISCO) is a 2017 ERC-20 token experiment with a fixed supply of 5,790,000, the population of Wisconsin. The repository is documentation only: it contains no Solidity source, no tests and no audit, and the one deployment (Ropsten testnet) no longer exists.

- Source: https://github.com/nirholas/WisconsinCoin.sol
- License: all rights reserved (see the LICENSE file)

## Repository layout

- `README.md`
- `LICENSE`
- `AGENTS.md`

## Setup

No package manifest is checked in and nothing needs installing.

## Commands

No build, test or lint scripts are declared in the tree. There is nothing to run. Verify documentation changes against the git history and the LICENSE file, and do not state anything about the contract that the repository cannot prove.

## Conventions

- Commit messages follow Conventional Commits (`type(scope): summary`), matching the existing history.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/WisconsinCoin.sol/issues
- Questions and ideas: https://github.com/nirholas/WisconsinCoin.sol/discussions
- Security issues: report privately at https://github.com/nirholas/WisconsinCoin.sol/security/advisories/new, never in a public issue.
