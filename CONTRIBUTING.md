# Contributing

## Local setup

```bash
dotnet tool restore
dotnet build EscPosKit.slnx
dotnet test EscPosKit.slnx
```

Before committing, format and check line endings; CI fails on either:

```bash
dotnet csharpier format .
dotnet format whitespace EscPosKit.slnx
```

C# files use CRLF and UTF-8 with BOM (see `.gitattributes` and `.editorconfig`). Warnings are errors.

## Pull requests

- Branch from `main`: `fix/...`, `feat/...`, `refactor/...`, `docs/...`, `chore/...`.
- Conventional commit subjects (`fix:`, `feat:`, `refactor:`, `docs:`, `chore:`, `style:`, `test:`). Keep commits small and self-contained; each should build and pass tests.
- New or changed command bytes need a test that pins the exact bytes, or a Verify snapshot in `test/EscPosKit.Tests/Snapshots`.
- Open the PR against `main` and wait for the `build` check.

Squash merging is disabled. Merge locally by fast-forward so the PR's commits land on `main` unchanged:

```bash
git checkout main
git pull --ff-only
git merge --ff-only <branch>
git push origin main
git push origin --delete <branch>
```

GitHub marks the PR as merged once `main` contains its commits.

## Releasing

Versions come from git tags through MinVer (`v` prefix, minimum `1.0`). A build without a tag gets a `1.x.y-alpha.0.<height>` version.

```bash
git tag -s v1.0.1 -m "EscPosKit 1.0.1"
git push origin v1.0.1
```

Pushing a tag matching `v<major>.<minor>.<patch>*` runs `release.yml`: build, test, pack, push to nuget.org with trusted publishing (`NuGet/login`, repository variable `NUGET_USER`), and a GitHub release with the packages attached. A tag containing `-` (for example `v1.1.0-rc.1`) publishes a prerelease.

nuget.org validates new packages for a few minutes before listing them. Prerelease versions stay published after the stable release; unlist one only when it is broken.
