# Draw.io Diagrams Editor — consignes du projet

Extension `electropol-fr.drawio-diagrams-editor`, dérivée de `hediet/vscode-drawio` (remote `upstream`). Gestionnaire de paquets : **yarn**.

## Publication — Trusted Publishing, AUCUN PAT (depuis le 02/12/2026)
Les PAT Marketplace et Open VSX sont **supprimés** : plus de publication depuis le poste. La seule voie : une étiquette `v<version>` déclenche [publier.yml](.github/workflows/publier.yml) (GitHub Actions, OIDC), qui publie sur le Marketplace PUIS sur Open VSX. L'ancien flux [deploy.yml](.github/workflows/deploy.yml) (PAT `MARKETPLACE_TOKEN`) est neutralisé : il ne fait plus que construire le `.vsix`.
1. « On prépare la publication » : version calver du jour dans package.json, CHANGELOG daté (titre de tête = cette version), todo, construction, enregistrement + envoi sur `main`.
2. « Publie » : `yarn publier` (vérifie CHANGELOG, enregistrement envoyé, étiquette libre, puis pose et envoie `v<version>`). `yarn publier --dry-run` construit le `.vsix` sans rien poser — il refuse lui aussi tant que la tête du CHANGELOG est « prochaine publication » ou ne porte pas la version de package.json.
3. Frank approuve : Actions → le travail → **Review deployments** → `marketplace`. Je surveille (`gh run watch <id>`), puis vérifie en ligne : `curl https://open-vsx.org/api/electropol-fr/drawio-diagrams-editor/<version>` (200) et `npx @vscode/vsce show electropol-fr.drawio-diagrams-editor`. Compter ~12 min entre « Published » et l'affichage.
4. Échec avant toute publication → corriger, retirer l'étiquette (`git push origin :v<version>` + `git tag -d`) et la reposer. Open VSX seul en échec → « Re-run jobs » (`--skip-duplicate` saute le Marketplace).
- **`@vscode/vsce` ≥ 4.1.1** obligatoire : la 4.0.0 envoie l'échange OIDC sans `api-version` (400 de la Marketplace). Versions figées exactes dans package.json : `@vscode/vsce` 4.1.1, `ovsx` 1.3.0 (gère `--trusted-publishing`).
- Le flux récupère le sous-module `drawio` (`submodules: true`) : sans lui, la construction échoue.
