# paramorph-checker

A checker for 3D parts. It will compare a part before and after a change and list what is different. It is part of [Paramorph Studio](https://github.com/YuvrajGupta1808/paramorph-studio), an open-source CAD app (a program for designing parts) for single 3D parts, and a personal project by Yuvraj Gupta.

It is for the shape of parts, not for code. Code is reviewed by [Paramorph Code Reviewer](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/reviewer/README.md), which is in paramorph-studio.

## Why it is a separate repo

The tool that changes a part should not be the one that says the change is right. So the checker will work outside the app, read the two saved files itself, and run without the app.

It will not be fully independent. It will use the same geometry engine as the app, Open CASCADE, so one fault in that engine [could mislead both](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/docs/product-requirements.md#limits-to-work-within).

## Status

### Works today

No code yet. Apart from this README, the repo holds only shared setup files, such as the CI workflows (automatic checks on GitHub), the coding rules in `CLAUDE.md` and the template for plans.

### Planned

One command that takes two STEP files, the part before and the part after, and writes a receipt. STEP is a file format that most CAD programs can read and write. The receipt will:

- list every face, hole and size that changed, appeared or went away,
- separate what was asked for from anything else that moved,
- answer pass, fail or "couldn't verify".

The checker is the first stage of Paramorph's own features. The requirements are [CHK-1 to CHK-7](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/docs/product-requirements.md#chk-the-checker-stage-1).

## Run and test

There is nothing to run or test yet. The first code brings its build and test commands in the same pull request. Until then, CI checks only [the pull request itself](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/standards/README.md#the-pipeline).

## How it fits with the other repos

None of these connections exists yet. This is the plan:

- [app](https://github.com/YuvrajGupta1808/paramorph-app): will show the receipt beside the changed part.
- [core](https://github.com/YuvrajGupta1808/paramorph-core): will send a change that failed the check back to the AI.
- [server](https://github.com/YuvrajGupta1808/paramorph-server): will give the same check to people who use Paramorph online.

The full list of repos is in [paramorph-studio](https://github.com/YuvrajGupta1808/paramorph-studio/tree/develop#repositories).

## License

[MIT](LICENSE)
