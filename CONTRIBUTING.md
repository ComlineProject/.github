# Contributing to Comline

For anyone contributing from outside the project, in every ComlineProject
repository. One with its own `CONTRIBUTING.md` adds to this. Maintainers follow
the [branch rules](https://comlineproject.github.io/docs/conduct/branch-rules/).

## Before you start

- **A bug fix, a test or a docs fix** can go straight to a pull request.
- **A change to the schema language, a wire format or envelope, the
  specification, or a public API** starts with an issue, so the design is agreed
  before you write the code.
- **A vulnerability** is never a public issue or pull request. Report it as the
  [security policy](https://github.com/ComlineProject/.github/blob/main/SECURITY.md)
  says.

## Pull requests

- One fix or feature each. Leave out unrelated cleanups and reformatting.
- A fix comes with a test that fails without it.
- Run the repository's tests before you open it, and say what you ran.
- If a check is wrong or in the way, say so in the pull request. Don't loosen it
  to get through.

## What happens next

- CI waits for a maintainer to start it, each time you push. That's the same for
  everyone from outside the project.
- A maintainer reviews it. This is a volunteer project, so it can take a while.
- It may be declined even if the code is good, when it doesn't fit where Comline
  is going. Asking in an issue first is the way to avoid that.

## AI tools

You may use them, on two conditions:

- **Say so.** Name the tool in the pull request, and what it wrote. Completing a
  line in your editor doesn't count.
- **Answer for it.** You have read and understood every line, run the tests
  yourself, and can explain the change in review.

The same goes for issues: report only what you have reproduced yourself. Pull
requests and issues that nobody can answer for are closed.

## License

There is no CLA. Your contribution is under the license that already covers the
files you change: the nearest `LICENSE` above them in the repository. By opening a
pull request, you confirm that you may contribute the code under that license.
