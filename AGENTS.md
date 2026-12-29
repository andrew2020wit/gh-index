# Instructions for agents

This repository is an index: [readme.md](readme.md) briefly describes the significant repositories of
<https://github.com/andrew2020wit>. There is no code, build or tests.

## Content rules

- The index is selective. A repository that is missing from it may have been left out on purpose:
  do not add old repositories without asking the user.
- List only public repositories. Never mention private ones.
- Agree changes to existing entries with the user before making them.
- Take facts from the repository itself (its readme, files, releases), do not guess.

## Entry format

```markdown
## Project Name

One or two sentences: what it is and what it is for.

- [Web app](https://...)
- [Releases](https://github.com/andrew2020wit/<repo>/releases)
- [Video guide](https://...)
- [Source code](https://github.com/andrew2020wit/<repo>)
```

- Write in simple English. Describe the purpose, not the implementation.
- Include only the links that exist, in this order: where to use or install the project (web app, store, releases),
  then the video, then the repository.
- Add the video link if the readme or the user guide of the project has one. Prefer the English video, and YouTube
  if the same video is also available as a file.
- Call the repository link `Source code` only if the source code is really there, otherwise `Repository`.
  For example, `foreign-reader` has only documentation, books and dictionaries.
- A project that belongs to another one is a `###` section under it, like the tools for Foreign Reader.
- Put a new entry next to similar projects, or at the end if there are none.

## Workflow

- To add new repositories, use the `update` skill: [.claude/skills/update/SKILL.md](.claude/skills/update/SKILL.md).
- Check that every added or changed link opens.
- Push only with the explicit consent of the user.
