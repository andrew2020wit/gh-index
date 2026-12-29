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
- A project that belongs to another one is a `###` section under it, like the Total War: Warhammer III mods.

## Project order

Each rule applies only among the projects that are equal by the rules above it:

1. Projects pinned in the GitHub profile go first.
2. Projects with a video guide go above projects without one.
3. Recently changed projects go higher, by the date of the last commit in the default branch.

- The `###` sections stay inside their project and follow the same order there.
- An entry with several repositories takes the date of the latest one. Projects that share a repository take
  the date of the last commit about the project itself.
- Moving an entry by these rules does not need the consent of the user.

## Workflow

- To add new repositories, use the `update` skill: [.claude/skills/update/SKILL.md](.claude/skills/update/SKILL.md).
- Check that every added or changed link opens.
- Push only with the explicit consent of the user.
