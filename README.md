# ❄️ winter-github

GitHub issue tooling for a [Winter](https://github.com/c5xlabs/winter) workspace: skills that file and refine issues in a format an agent can pick up cold and build from.

📚 **Documentation:** <https://paul-gross.github.io/winter-docs/ecosystem/winter-github/>

## ✨ Features

- **Issue filing**: `/wg-issue` drafts a complete issue from the current conversation, confirms the target repository and the content with you, and files it
- **Issue refinement**: `/wg-refine` updates an existing issue with you, or works through the requests left in its comments
- **A format agents build from**: context, current and desired behavior, acceptance criteria, what is out of scope, and references into the code
- **Repository selection**: works out which of the workspace's repositories an issue belongs to from what you were discussing
- **Epics**: files a large effort as a parent issue with its children linked as sub-issues

## 🚀 Installation & Setup

1. Add to the workspace's `.winter/config.toml`:

   ```toml
   [[standalone_repository]]
   name = "winter-github"
   url = "git@github.com:c5xlabs/winter-github.git"
   path = ".winter/ext/github"
   ```

2. Run `winter workspace setup`. The `wg` in the skills' names is the extension's default prefix; set `prefix` in the declaration to change it.
3. Install [`gh`](https://cli.github.com/) and sign in:

   ```sh
   gh auth login --hostname github.com
   ```

4. Run `winter workspace doctor`, which checks that `gh` is installed, signed in, and can reach GitHub.

## Contributing

winter-github is built by its maintainers and the agents they run. Ideas and suggestions are very welcome.
[CONTRIBUTING.md](./CONTRIBUTING.md) says how a change lands here.

## License

Source-available under the Functional Source License 1.1 (FSL-1.1-ALv2). Each version converts to Apache License 2.0 two
years after it is made available. See [LICENSE](./LICENSE).
