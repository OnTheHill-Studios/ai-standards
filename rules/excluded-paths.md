# Excluded Paths

Do not read, create, modify, or delete any files under the following paths. They are managed by Unity, the IDE, or build tooling and must never be touched by an implementing agent.

| Path | Managed By |
|------|-----------|
| `Library/` | Unity Editor (asset cache, compiled artifacts) |
| `Temp/` | Unity Editor (temporary build files) |
| `.vs/` | Visual Studio (IDE state) |
| `obj/` | MSBuild (intermediate build output) |
| `Logs/` | Unity Editor (runtime logs) |

If a task seems to require touching one of these directories, stop and ask the project owner for clarification.
