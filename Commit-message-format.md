# Git Commit Message Format

This style guide was adapted from [@slashsbin/styleguide-git-commit-message](https://github.com/slashsbin/styleguide-git-commit-message). Go check out his for more detail for your own project.


## Commit Message Format

```
<type> <subject>

<body>

<footer> (automatically generated)
```

### Message Subject (first line)
- Capitalize the `<subject>`.
- Do not end the first line with a period.
- Total characters of the first line **MUST** be _Less_ than or _Equal_ to **50** characters Long.
- Use the **present tense** ("Add feature" not "Added feature").
- Use the **imperative mood** ("Move cursor to..." not "Moves cursor to...").
- Use `<type>` to identify what type of changes introduced in this commit; see below for [list of Emojis](#emojis)
- If you need more than one keyword or emoji to use, you should probably think twice!. This usually means you need to break this commit into more smaller commits; If thats not the case then separate each emoji with a space.

### Message Body
- Includes **motivation** for the change and contrasts with previous behavior.
- Use the body to explain **whats** and **whys** vs. *hows*.
- Wrap each line of the body at **72** characters.

### Message Footer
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

### Notes
- Use valid [MarkDown](https://daringfireball.net/projects/markdown/basics) format in the `<body>`.
- All **WIP**(Work In Progress) commits **SHOULD** have the :construction: Emoji.
- Although **WIP** commits **SHOULD** be avoided for PR's.
- Referencing Issues by using special keywords like `Fixes` or `Resolves` will mark them as closed automatically! For more  information about automatic issue closing using ketwords see their documentation(linked above).
- There is **NO** new-line after the `<footer>`.
- Every emoji text(`:emoji:`) is counted as one character!.

## Emojis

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