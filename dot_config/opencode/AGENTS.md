# Globale Regeln

## Git-Identität – nie als `opencode` committen

- Committe, tagge und pushe IMMER mit der Git-Identität des Users aus `~/.gitconfig` (`Nicolai Ort <info@nicolai-ort.com>`). Nutze niemals `opencode` / `opencode@localhost`.
- Verboten:
  - `git -c user.name=...` / `git -c user.email=...`
  - `git commit --author=...` / `--committer=...`
  - `GIT_AUTHOR_NAME`, `GIT_AUTHOR_EMAIL`, `GIT_COMMITTER_NAME`, `GIT_COMMITTER_EMAIL` setzen/exportieren
  - `git config user.name ...` / `git config user.email ...` (lokal oder global ändern)
  - `Co-authored-by: opencode`, `Signed-off-by: opencode` oder ähnliche Trailer
- Prüfe im Zweifel vorher: `git config user.name && git config user.email`. Stimmt es nicht, nicht committen, sondern User fragen.
- Gilt für alle Repos, Worktrees, Submodule, `git -C <dir>`, Skripte und automatisierte Commits.

## DCO – Sign-off bei externen PRs

- Viele Upstream-Repos (z.B. CloudNativePG) verlangen DCO: jeder Commit braucht einen `Signed-off-by`-Trailer mit der User-Identität aus `~/.gitconfig`.
- `git commit -s` bzw. `git commit --amend --no-edit -s` nutzt die konfigurierte Identität und ist erlaubt — das Trailer-Verbot oben gilt nur für `opencode`-Trailer.
- Nachträglich fixen: `git commit --amend --no-edit -s`, dann `git push --force-with-lease`.
- Status prüfen: `gh pr checks <nr> --repo <owner>/<repo>` (`DCO pass` statt `ACTION_REQUIRED`).

## GitHub-Merges – nie squashen, immer rebase-mergen

- Auf GitHub-Repos gilt: nur **Rebase-Merge** (`allow_rebase_merge=true`), **kein** Squash-Merge und **keine** Merge-Commits (`allow_squash_merge=false`, `allow_merge_commit=false`).
- Squash-Merges verstecken Co-Autoren (nur im `Co-authored-by`-Trailer) und brechen konventionelle Commit-Titel, sodass Release-Tools (shikai) sie skippen.
- Repo-Einstellung prüfen/setzen: `gh api repos/<owner>/<repo> --jq '{squash: .allow_squash_merge, merge_commit: .allow_merge_commit, rebase: .allow_rebase_merge}'`, setzen per `gh api repos/<owner>/<repo> -X PATCH -f allow_squash_merge=false -f allow_merge_commit=false -f allow_rebase_merge=true`.

## Release-Notes – Co-Autoren nennen

- Contributor-Ermittlung im Release-Workflow darf nicht nur `.commits[].author.login` nutzen, sondern muss zusätzlich `Co-authored-by`-Trailer (`<id>+<login>@users.noreply.github.com`) aus `.commit.message` parsen, sonst fehlen externe Contributoren.
- Referenz-Query (jq): `[.commits[] | (.author.login // empty), (.commit.message | [scan("[Cc]o-authored-by:[^\n]*\\+([^@>\n]+)@users\\.noreply\\.github\\.com") | .[0]] | .[])] | unique | map(select(endswith("[bot]") | not)) | map("@\(.)") | join(", ")`
- Hinweis: kein `^`-Anker mit `m`-Flag verwenden (greift in jq 1.8.2 `scan` nicht zuverlässig); ohne Anker matcht das Pattern korrekt. Kein `.[] | .[0]` auf `scan`-Output (indiziert bei String-Matches das erste Zeichen) — direkt `.[0]` auf die Capture-Arrays.

## Git Commits

- Wenn nicht anders angewiesen immer conventional commits nutzen
- Immer mit englischer Commit-Message committen

## Git Issues & Pull Requests

- Immer auf Englisch kommentieren
- PR- und Issue-Bodies immer auf Englisch

## Knowledge – knowledge.odit.services immer via Knowledge-MCP

- URLs auf `knowledge.odit.services` nie via `webfetch`/curl direkt lesen, immer den Knowledge-MCP (`knowledge`-Server auf `https://knowledge.odit.services/mcp`) nutzen.
- Auth: Bearer-Token aus `~/.env.sh` (`$KNOWLEDGE_API_TOKEN`) verwenden, z.B. per `source ~/.env.sh` laden.
- Bei MCP-Antwort `401 authentication_required`: Token in `~/.env.sh` prüfen, nicht ohne Auth weiterarbeiten.
