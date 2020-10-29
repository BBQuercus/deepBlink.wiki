Contributions are welcome 🙇, and they are greatly appreciated! Every little bit helps, and credit 💳 will always be given.

## Content
* [🐛 Bug reports](#bug-reports)
* [📚 Documentation improvements](#documentation-improvements)
* [✨ Feature request and feedback](#feature-request-and-feedback)
* [💻 Development](#development)
* [🦮 Pull Request Guidelines](#pull-request-guidelines)
* [🎨 Commit Message Style guide](#commit-message-style-guide)

## Bug reports

When [reporting a bug](https://github.com/bbquercus/deepblink/issues) please include:
* Your operating system name and version.
* Any details about your local setup that might be helpful in troubleshooting.
* Detailed steps to reproduce the bug.


## Documentation improvements

DeepBlink could always use more documentation, whether as part of the official deepblink docs, in docstrings, or even on the web in blog posts, articles, and such. As the build process takes a while, please make sure to combine multiple changes (such as typos) into a single pull request.


## Feature requests and feedback

The best way to send feedback is to [file an issue](https://github.com/bbquercus/deepblink/issues).

If you are proposing a feature:
* Explain in detail how it would work.
* Keep the scope as narrow as possible, to make it easier to implement.
* Remember that this is a volunteer-driven project, and that code contributions are welcome :)


## Development

To set up `deepblink` for local development:

1. Fork [deepblink](https://github.com/bbquercus/deepblink/) (look for the "Fork" button).
2. Clone your fork locally: `git clone git@github.com:BBQuercus/deepBlink.git`.
3. Create a branch for local development with `git checkout -b name-of-your-bugfix-or-feature`. Now you can make your changes locally.
4. Install the conda development environment with `conda env create -f environment.yml`. Activate it and work as desired.
5. In case some conda versions are outdated, be sure to update and add them to the PR with `conda env export > environment.yml`.
6. When you're done making changes run all the checks and docs builder with [tox](https://tox.readthedocs.io/en/latest/install.html) one command: `tox -v`.
7. Commit your changes once `tox` is happy and push your branch to GitHub.
8. Submit a [pull request](#pull-request-guidelines) through the GitHub website.


## Pull Request guidelines

All pull requests are code reviewed by the core development team. For larger changes make sure to:

1. Follow the [commit message style guide](#commit-message-style-guide) to keep things consistent.
2. Include passing tests (run `tox`)\*.
3. Update documentation when there's new API, functionality etc.

\* If you don't have all the necessary python versions available locally you can rely on Travis - it will [run the tests](https://travis-ci.org/github/bbquercus/deepblink/pull_requests) for each change you add in the pull request. It will be much slower though ...


## Commit message style guide

This style guide was adapted from [@slashsbin/styleguide-git-commit-message](https://github.com/slashsbin/styleguide-git-commit-message). Go check out his for more detail for your own project.

#### Format

```
<type> <subject>

<body>

<footer> (automatically generated)
```

#### Message Subject (first line)
- Capitalize the `<subject>`.
- Do not end the first line with a period.
- Total characters of the first line **MUST** be _Less_ than or _Equal_ to **50** characters Long.
- Use the **present tense** ("Add feature" not "Added feature").
- Use the **imperative mood** ("Move the cursor to..." not "Moves cursor to...").
- Use `<type>` to identify what type of changes introduced in this commit; see below for [list of Emojis](#emojis)
- If you need more than one keyword or emoji to use, you should probably think twice!. This usually means you need to break this commit into more smaller commits; If that's not the case then separate each emoji with space.

#### Message Body
- Includes **motivation** for the change and contrasts with previous behavior.
- Use the body to explain **whats** and **whys** vs. *hows*.
- Wrap each line of the body at **72** characters.

#### Message Footer
- Reference issues this commit is related to with the status of that Issue; Ex. `Issue #27`, `Ref T27` or `Ref T27, T56` or `Fixes T8`.
- Supported issue tracker status keywords:
  - Fixes/Fixed
  - Closes/Closed
  - Resolves/Resolved
  - Ref
  - Issue/Issues
- More info on issue tracker status keywords on [GitHub Issues](https://help.github.com/articles/closing-issues-using-keywords/)
- It's also recommended to use _Full URL to the Issues_, instead of just issue ID Number; Doing so will ease browsing issues from terminal.
- In the case of multiple issues separate them with commas, Ex. `Closes #27, #56`.

#### Notes
- Use valid [MarkDown](https://daringfireball.net/projects/markdown/basics) format in the `<body>`.
- All **WIP**(Work In Progress) commits **SHOULD** have the :construction: Emoji.
- Although **WIP** commits **SHOULD** be avoided for PRs.
- Referencing Issues by using special keywords like `Fixes` or `Resolves` will mark them as closed automatically! For more information about automatic issue closing using keywords see their documentation(linked above).
- There is **NO** new-line after the `<footer>`.
- Every emoji text(`:emoji:`) is counted as one character!.

#### Emojis

| Emoji | Raw Emoji Code | Description |
|:---:|:---:|---|
| :art: | `:art:` | when improving the **format**/structure of the code |
| :newspaper: | `:newspaper:` | when creating a **new file** |
| :pencil: | `:pencil:` | when **performing minor changes/fixing** the code or language |
| :racehorse: | `:racehorse:` | when improving **performance** |
| :books: | `:books:` | when writing **docs** |
| :bug: | `:bug:` | when reporting a **bug**, with `@FIXME` Comment Tag |
| :ambulance: | `:ambulance:` | when fixing a **bug** |
| :fire: | `:fire:` | when **removing code** or files |
| :tractor: | `:tractor:` | when **change file structure**. Usually together with :art: |
| :hammer: | `:hammer:` | when **refactoring** code |
| :umbrella: | `:umbrella:` | when adding **tests** |
| :green_heart: | `:green_heart:` | when fixing the **CI** build |
| :lock: | `:lock:` | when dealing with **security** |
| :arrow_up: | `:arrow_up:` | when upgrading **dependencies** |
| :arrow_down: | `:arrow_down:` | when downgrading **dependencies** |
| :construction: | `:construction:` | **WIP**(Work In Progress) Commits |
| :gem: | `:gem:` | New **Release** |
| :tada: | `:tada:` | **Initial** Commit |
| :sparkles: | `:sparkles:` | when introducing **New** Features |
| :handshake: | `:handshake:` | when **Merge files** |