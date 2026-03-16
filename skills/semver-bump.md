Bump the semver version of the current project, commit, tag, and push the tag to GitHub.

The bump type is: $ARGUMENTS

If no bump type was provided, default to patch.

Steps:
1. Read `Cargo.toml` in the current working directory to find the current `version = "X.Y.Z"`.
2. Compute the new version based on the bump type:
   - patch: increment Z, reset nothing
   - minor: increment Y, reset Z to 0
   - major: increment X, reset Y and Z to 0
3. Edit `Cargo.toml` to set the new version string.
4. If `eps.toml` exists in the current directory, also update its `version = "..."` field to match.
5. Run `cargo build --release` to update `Cargo.lock` with the new version. If it fails, stop and report — do not commit.
6. Stage `Cargo.toml`, `Cargo.lock`, and `eps.toml` (if it exists):
   `git add Cargo.toml Cargo.lock`
   `git add eps.toml` (only if present)
7. Commit:
   `git commit -m "chore: bump version to vX.Y.Z"`
8. Tag:
   `git tag vX.Y.Z`
9. Push the branch and the tag:
   `git push origin main`
   `git push origin vX.Y.Z`
10. Report the new version and tag URL.
