# Verifying winter-github

The verification methods for a change to this repository.

## Commands

Run from the repository root.

| Method | Command |
|--------|---------|
| `winter-github:shellcheck` | `shellcheck scripts/*.sh` |

[CI](../../.github/workflows/ci.yml) runs it on every push and pull request.

## Manual testing

### Injection tests (`winter-github:manual-injection`)

Owed after changing `skills/issue/SKILL.md` or `skills/refine/SKILL.md`. Run the scenarios in [injection-tests.md](../injection-tests.md) in a live session. A pass shows each scenario's expected behavior.

### Doctor probes (`winter-github:manual-doctor`)

Owed after changing `scripts/doctor.sh`. In a workspace that installs this checkout, run `winter workspace doctor`. A pass reports each `gh` prerequisite as it really is on that machine.

## Tools

None. The injection tests need an authenticated `gh` and, for `refine`, an issue whose comments can be edited.
