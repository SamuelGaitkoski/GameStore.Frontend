# CLAUDE.md

## Project

Follow-along implementation of Julio Casal's **Blazor Full Course For Beginners** YouTube video, the frontend for the GameStore REST API:
https://www.youtube.com/watch?v=RBVIclt4sOo&list=PLeD0-5Hw0ZJ8U7NmCqObexO-mnuts2vi1&index=4

- Target framework: .NET 8 (SDK 8.0.x, ASP.NET Core runtime 8.0.x).
- Blazor app with server-side rendering.
- Backend: the **GameStore.Api** project in `~/Projects/GameStore` (https://github.com/SamuelGaitkoski/GameStore), served at `http://localhost:5277`.
- Implement things the way the course does. Don't add patterns, libraries, or refactors the course doesn't use unless asked.

## Code review

- Do NOT run the Codex/DeepSeek `review-dirty` review before committing in this repo. This overrides the global instruction.

## Committing and pushing

Always commit and push right after finishing anything the user asks for. Don't ask first.

When committing and pushing:

- Make **one commit per file**. Every changed, added, or deleted file gets its own commit.
- Use **Conventional Commits** for the subject line (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`, `build:`, etc.), with an optional scope, e.g. `feat(ui): add games page`.
- **No description/body.** The message is the subject line plus the Co-Authored-By trailer, and nothing else:

  ```
  docs: add readme

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  ```

- Push to `origin main` after committing.
