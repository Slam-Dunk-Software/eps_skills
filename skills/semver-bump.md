Bump the semver version of the current project, commit, tag, and push the tag to GitHub.

The bump type is: $ARGUMENTS

If no bump type was provided, default to patch.

Steps:
1. Run `git status --short` and check for any modified or untracked source files (anything in `src/`, `*.rs`, `*.js`, `*.html`, etc.). If there are uncommitted changes to source files, **stop and report them** — do not proceed until they are committed or the user explicitly says to skip them. Version bumps must not silently leave unreleased code behind.
2. Read `Cargo.toml` in the current working directory to find the current `version = "X.Y.Z"`.
3. Compute the new version based on the bump type:
   - patch: increment Z, reset nothing
   - minor: increment Y, reset Z to 0
   - major: increment X, reset Y and Z to 0
4. Edit `Cargo.toml` to set the new version string.
5. If `eps.toml` exists in the current directory, also update its `version = "..."` field to match.
6. Run `cargo build --release` to update `Cargo.lock` with the new version. If it fails, stop and report — do not commit.
7. Stage `Cargo.toml`, `Cargo.lock`, and `eps.toml` (if it exists):
   `git add Cargo.toml Cargo.lock`
   `git add eps.toml` (only if present)
8. Commit:
   `git commit -m "chore: bump version to vX.Y.Z"`
9. Tag:
   `git tag vX.Y.Z`
10. Push the branch and the tag:
    `git push origin main`
    `git push origin vX.Y.Z`
11. Report the new version and tag URL.
