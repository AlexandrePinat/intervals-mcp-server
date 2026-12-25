# intervals-mcp-server — fork AlexandrePinat

Serveur MCP Intervals.icu derrière le connecteur « Coach MCP » du coach trail.

## Dev et tests

- Installer : `uv sync --frozen --extra dev`.
- Les deux contrôles de la CI :
  - `uv run --frozen pytest`
  - `uv run --frozen --with pylint pylint --disable=C0301 --fail-under=9.5 --fail-on=E $(git ls-files '*.py')`
- `AGENTS.md` et `CONTRIBUTING.md` sont ceux de l'upstream, gardés tels quels pour éviter les conflits au report : leurs commandes et leur format de titre de PR ne valent pas pour ce fork.

## Runtime distant : la prod ne tourne pas depuis ce repo

- Un push sur `main` qui touche `src/`, `Dockerfile`, `pyproject.toml` ou `build-container.yml` lance la CI `build-container`, qui pousse l'image `coach-mcp-coachmcpcontainer:<sha8>` sur le registre Cloudflare. **Rien n'est déployé à ce stade.**
- Le déploiement se fait depuis le repo sibling `coach-trail-running` : reporter le tag dans `infra/oauth-worker/wrangler.jsonc` par une PR (le pin est commité), puis lancer `npm run deploy` depuis ce dossier, sur un checkout à `origin/main` (`predeploy` refuse sinon). Runbook : `coach-trail-running/infra/oauth-worker/SETUP.md`, § Déploiement.
- N'épingler qu'un SHA dont tous les contrôles sont verts : `build-container` part en même temps que les tests, une image existe donc même s'ils échouent (décision du 2026-12-25).
- Prod = Worker Cloudflare `coach-mcp`, qui sert un Container Python.
- Repo public, ce fichier compris : aucun secret, aucun account ID.

## Upstream (`mvilanova/intervals-mcp-server`)

- Les issues sont désactivées sur le fork : « les issues du dépôt » désignent celles de l'upstream.
- Reporter `upstream/main` par un merge, dans une PR mergée en **merge commit** (pas en squash), pour que `git log origin/main..upstream/main` reste vide.
- Après un clone : `gh repo set-default AlexandrePinat/intervals-mcp-server`. Sans ce réglage, `gh` vise l'upstream, et il faut passer `--repo`.

## Pièges

- Relire `git diff` avant de stager, puis `git add <fichier>`, pas `git add -A` : les hooks `typos` et `ruff --fix` modifient des fichiers hors du changement voulu (décision du 2026-09-03).
- `uv.lock` peut bouger dès qu'un `uv run` ou un `uv sync` tourne sans `--frozen`. `.claude/settings.json` pose `UV_FROZEN=1` pour les sessions Claude ; ailleurs, passer `--frozen`. Avec cette variable, `uv lock` ne relocke rien et sort en code 0 : pour un relock voulu, `env -u UV_FROZEN uv lock`.
- `.gitignore`, repris de l'upstream, ignore `CLAUDE.md` et `.claude/` : les deux fichiers suivis l'ont été par `git add -f`, et un nouveau fichier sous `.claude/` le demande aussi.
- Le hook `typos` anglicise les commentaires en français (« sur » devient « sure », « complet » devient « complete ») : lancer les autres hooks avec `SKIP=typos uv run --frozen pre-commit run --files …`. `pyproject.toml` protège `include_normalised`, vrai nom de paramètre, et ce fichier.
