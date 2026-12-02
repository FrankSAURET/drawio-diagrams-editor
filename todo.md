# À faire

1. ✅ Publication 2026.11.0 (22/11/2026) sur le Marketplace et Open VSX, étiquette `v2026.11.0` — v2026.11.0.36.
2. ✅ Fais moi un npm run publier qui publie à la fois sur vscode marketplace et openvsx — fait en v2026.9.0.24.
3. ✅ l'export svg marche presque (il manque l'ombre) par contre copier, le collage n'est pas fidèle, et copier en svg non plus — v2026.9.0.26, **à vérifier par Frank** dans Word / Inkscape / Kablix.
4. ✅ Le numéro de version affiché en haut à droite incluera le numéro de build — v2026.9.0.26.
5. ✅ Mise à jour vers dernière version de draw.io si c'est opportun — v32.7.4 en v2026.9.0.27.
6. ⬜ Amont hediet 1.19.0 (06/11) : réglage « configuration Draw.io » + dialogue Configuration (clés API en stockage secret), retrait d'un réglage de thème inutilisé — à examiner, conflit probable avec nos réglages. **Attend l'accord de Frank** (rien fusionné). Dernier amont examiné : `ab3627e`.
7. ✅ Copier / copier en SVG ne donnait plus rien dans Word ; copier = SVG par défaut, « Copier en SVG » retiré — v2026.9.0.28, **à vérifier par Frank** dans Word.
8. ✅ Collage Word : alignements, gras, italique et traits séparateurs des blocs perdus — v2026.9.0.29, **à vérifier par Frank** sur « Passerelle sur le Brivet ».
9. ✅ Conversion des étiquettes HTML appliquée aussi à l'export SVG (option A, toujours) — v2026.9.0.30, **à vérifier par Frank** dans Word.
10. ✅ Formules mathématiques à l'export SVG / copie : dessinées dans Word au lieu du texte source — v2026.9.0.31, **à vérifier par Frank**.
11. ✅ `.vsix` de la v2026.9.0.31 non construit (greffons bloqués par le travail en cours sur le menu) — levé : `.vsix` construit en v2026.9.0.32.
12. ✅ Menu Fichier : « Exporter… » (doublon) et « Convertir… » retirés, « Exporter en tant que » renommé « Exporter » et placé après « Importer » — v2026.9.0.32.
13. ✅ Supplément > Thème : nouveau thème « Coloré », icônes en couleur aspect 3D libres — v2026.9.0.33, **à vérifier par Frank** en clair et en sombre.
14. ✅ Menu Zoom « Ajuster au contenu » + menu des pages / onglet « Ajuster la page au contenu » — v2026.9.0.34, **à vérifier par Frank**.
15. ✅ « Ajuster au contenu » absent de la liste du zoom de la barre d'outils — v2026.9.0.35.
16. ✅ Intégration continue GitHub en échec à chaque envoi (macOS) — v2026.11.0.37.
17. ✅ Intégration continue ramenée à Windows seul (règle globale « tests multiplateforme ») — v2026.11.0.38.
18. ✅ Matrice 3 OS rétablie sur GitHub ; tests locaux sur Windows seul — v2026.11.0.39.
19. ✅ Publication par Trusted Publishing (OIDC), plus aucun PAT — v2026.11.0.40.
20. ⬜ Frank : enregistrer la politique Trusted Publishing sur la Marketplace (éditeur electropol-fr) et sur open-vsx.org — dépôt `FrankSAURET/drawio-diagrams-editor`, flux `publier.yml`, environnement `marketplace`. Sans elle, la première publication échoue.

# v2026.11.0.40 — Publication par Trusted Publishing, aucun PAT

1. ✅ `@vscode/vsce` figée à **4.1.1** (au lieu de `^3.2.1`) et `ovsx` à **1.3.0** (au lieu de `^0.1.0-next`), versions exactes. `api-version=7.2-preview.1` vérifié dans `oidc.js`.
2. ✅ Nouveau flux [publier.yml](.github/workflows/publier.yml), recopié de Kablix : étiquette `v<version>` → approbation (environnement `marketplace`) → Marketplace (`--oidc`) puis Open VSX (`--trusted-publishing`), `--skip-duplicate`, actions figées par SHA, sous-module `drawio` récupéré.
3. ✅ [publier.mjs](scripts/publier.mjs) remplacé par celui de Kablix : ne publie plus, vérifie puis pose et envoie l'étiquette ; `--dry-run` construit le `.vsix`.
4. ✅ [deploy.yml](.github/workflows/deploy.yml) neutralisé : l'étape `build-and-publish` (secret `MARKETPLACE_TOKEN`) retirée, reste lint + construction + `.vsix` en pièce jointe. [build-and-publish.ts](scripts/build-and-publish.ts) marqué obsolète.
5. ✅ [CLAUDE.md](CLAUDE.md) créé : section « Publication — Trusted Publishing, AUCUN PAT ».
6. ℹ️ Essai `yarn publier --dry-run` : refusé par le garde-fou (tête du CHANGELOG « 2026.11.1 (prochaine publication) »), comportement voulu. Construction vérifiée avec la même commande `vsce package` 4.1.1 : `.vsix` de 21,87 Mo, 2411 fichiers.
7. ℹ️ Lot sans code d'extension : pas de `.vsix` installé, pas d'entrée CHANGELOG.

# v2026.11.0.39 — Intégration continue : retour aux 3 OS

1. ✅ [test.yml](.github/workflows/test.yml) : matrice Windows + macOS + Linux, `fail-fast: false`. La v.38 avait mal lu la consigne.
2. ✅ Règle globale `~/.claude/rules/tests-multiplateforme.md` corrigée : tests locaux sur la machine de Frank (Windows), GitHub teste les 3 OS.
3. ℹ️ Lot sans code d'extension : pas de `.vsix`, pas d'entrée CHANGELOG.

# v2026.11.0.38 — Intégration continue : Windows seul

1. ✅ [test.yml](.github/workflows/test.yml) : matrice 3 OS retirée, `runs-on: windows-latest`. Règle globale `~/.claude/rules/tests-multiplateforme.md` : code portable sur les 3 OS, tests sur la plateforme de Frank.
2. ℹ️ Le collage est natif au navigateur, aucun code de l'extension ne dépend de `Ctrl`/`Cmd` : rien de propre à macOS à simuler. `ControlOrMeta+V` reste dans le test.
3. ℹ️ Lot sans code d'extension : pas de `.vsix`, pas d'entrée CHANGELOG.

# v2026.11.0.37 — Intégration continue GitHub : échec macOS

1. ✅ **Cause** : [test-webview.mjs](scripts/test-webview.mjs) collait avec `Control+V` ; sur macOS le collage est `Cmd+V`, rien n'était collé → « bloc Usager non retrouvé ». Windows apparaissait « annulé » par l'échec macOS (fail-fast).
2. ✅ Collage via `ControlOrMeta+V` (Playwright) ; `fail-fast: false` dans [test.yml](.github/workflows/test.yml).
3. ℹ️ Lot sans code d'extension : pas de `.vsix`, pas d'entrée CHANGELOG. Amont : rien de neuf depuis `ab3627e`.

# v2026.11.0.36 — Publication 2026.11.0

1. ✅ CHANGELOG daté (22/11/2026), `version` = `2026.11.0`, `buildNumber` = `2026.11.0.36`.
2. ✅ `test-webview` OK, `.vsix` construit, publié sur Open VSX et le Marketplace (par Frank : le jeton du Marketplace n'était pas visible depuis la session Claude).
3. ✅ Étiquette `v2026.11.0` ; section `2026.11.1 (prochaine publication)` ouverte dans le CHANGELOG.
4. ℹ️ Langues : EN (base) et FR seulement, aucune traduction en attente. Amont : rien de neuf depuis `ab3627e`.

# v2026.9.0.35 — « Ajuster au contenu » dans la liste du zoom

1. ✅ **Cause** : `createZoomInput` (EditorUi.js) passe `viewZoom.funct` à `addMenuHandler` lors de la construction de la barre d'outils, avant le chargement des greffons ; remplacer `funct` restait sans effet sur cette liste.
2. ✅ [fitToContent.ts](drawio-custom-plugins/src/fitToContent.ts) : `menus.addMenuItems` habillé en permanence ; `vscode.fitContent` inséré après `fitWindow` (seule liste de Draw.io qui le contient).
3. ✅ [test-webview.mjs](scripts/test-webview.mjs) : vrai clic sur `.geZoomInput`, lecture du menu affiché. Échoue avec l'ancien code, passe avec le nouveau.

# v2026.9.0.34 — Ajuster au contenu (zoom et page)

1. ✅ **Nouveau greffon [fitToContent.ts](drawio-custom-plugins/src/fitToContent.ts)** : action `vscode.fitContent` = `fitDiagramToWindow(null, null, false, true)` (boîte des cellules, sélection et pages ignorées, zoom sans plafond), insérée après `fitWindow` dans `viewZoom` (habillage temporaire de `menus.addMenuItems`).
2. ✅ Action `vscode.fitPageToContent` : boîte du contenu arrondie à l'entier, toutes les cellules de tous les calques déplacées à (0, 0) (Draw.io aligne les pages sur des multiples de leur taille), `ChangePageSetup` (format / `pageScale`), le tout dans un seul `beginUpdate` → une annulation. Puis `fitPage`. Marge nulle.
3. ✅ Ajoutée au sous-menu `currentPage` (bouton ≡) et au clic droit d'onglet (`createPageMenu` habillé ; la page visée est sélectionnée d'abord).
4. ✅ [test-webview.mjs](scripts/test-webview.mjs) 5 sexies : ordre dans le menu Zoom, présence dans les deux menus de page, zoom modifié, contenu à l'origine, format = contenu, une seule page, annulation.
5. ⏳ Libellés EN par défaut ; autres langues que le français avant publication.

# v2026.9.0.33 — Thème « Coloré »

1. ✅ **Nouveau [coloredIcons.ts](src/DrawioClient/coloredIcons.ts)** : 69 icônes SVG maison (dégradé, reflet, ombre portée), une par clé `Editor.xxxImage` (barre d'outils, texte, Format > Disposer, tableaux, édition). Adresses `data:` non base64, parenthèses encodées (lues dans `url(...)` sans guillemets), marqueur `vscolore` lisible.
2. ✅ [Config.ts](src/Config.ts) : valeur `colore` → `ResolvedDrawioTheme("kennedy", apparence, "colore")` ; Draw.io reçoit `ui=kennedy`, la barre d'état affiche `colore`. Ajoutée au sélecteur (libellé « Coloré » via `l10n.t("Colorful")`) et à l'énumération du réglage.
3. ✅ [webview-content.html](src/DrawioClient/webview-content.html) : `$$coloredIcons$$` substitué dans `Editor` juste avant `App.main()` (Draw.io lit ces images à la construction de l'interface) ; règle CSS `filter:none` sur tout élément marqué `vscolore` en mode sombre (Draw.io inverse les boutons).
4. ℹ️ Mode en ligne (`offline=false`) : interface Kennedy sans icônes colorées (pas d'accès au code de la page distante).
5. ⏳ Libellé « Colorful » : traductions autres que le français avant publication.

# v2026.9.0.32 — Menu Fichier : un seul « Exporter »

1. ✅ **Doublon confirmé** : « Exporter… » (quickpick VS Code : `.svg`, `.png`, `.drawio`) ne faisait qu'un sous-ensemble du sous-menu natif « Exporter en tant que » (PNG, JPEG, SVG, PDF, HTML, XML…), dont les téléchargements passent déjà par l'extension.
2. ✅ [menu-entries.ts](drawio-custom-plugins/src/menu-entries.ts) : actions `vscode.export` et `vscode.convert` supprimées ; le sous-menu natif `exportAs` est masqué pendant la construction d'origine du menu (`hiddenMenuItems` temporaire), puis réinséré après « Importer » avec le libellé `export`. Types ajoutés dans [drawio-types.d.ts](drawio-custom-plugins/src/drawio-types.d.ts).
3. ✅ Branches `invokeCommand` `export`/`convert` retirées ([DrawioEditorService.ts](src/DrawioEditorService.ts), [types.d.ts](drawio-custom-plugins/src/types.d.ts)). Les commandes de palette `export` et `convert` restent.
4. ✅ [test-webview.mjs](scripts/test-webview.mjs) : ouverture réelle du menu Fichier, contrôle de l'ordre et de l'absence des anciennes entrées.

# v2026.9.0.31 — Formules MathJax converties à l'export SVG et à la copie

1. ✅ [htmlLabelsToSvg.ts](drawio-custom-plugins/src/htmlLabelsToSvg.ts) : `flattenMath` transforme chaque `mjx-container > svg` en `<g transform="translate scale">` d'après `viewBox` et la boîte à l'écran ; `<use>` remplacés par une copie du glyphe (sans `id`), `currentColor` remplacé par la couleur calculée. Texte et fonds à l'intérieur des `mjx-container` ignorés par les étapes 1 et 2.
2. ✅ Feuille de style MathJax (`mjx-…`, copiée par Draw.io dans les `<defs>`) reprise dans chaque Shadow DOM : formules « display » toujours en bloc centré.
3. ✅ [exportSvgText.ts](drawio-custom-plugins/src/exportSvgText.ts) : l'exclusion `mathEnabled` est levée. Draw.io compose MathJax de façon synchrone dans `getSvg` (Editor.js). Seul cas laissé tel quel : bundle MathJax pas encore chargé.
4. ✅ [test-webview.mjs](scripts/test-webview.mjs) 5 quinquies : maths activées, étiquette `<b>Aire</b> : \`x^2+1\`` → plus de `foreignObject`, gras conservé, plus de source `x^2`, ni `use` ni `mjx`. Variable `PLUGIN_FILE` pour tester une construction isolée. Vérifié aussi en image (Chrome) et dans Word (COM → PDF).

# v2026.9.0.30 — Export SVG : étiquettes HTML en texte SVG natif

1. ✅ **Nouveau greffon [exportSvgText.ts](drawio-custom-plugins/src/exportSvgText.ts)** : `ui.exportSvg` habillé d'un drapeau ; pendant l'appel (synchrone jusqu'à `Graph.getSvg`), `getSvg` neutralise l'avertissement « Text is not SVG » et passe le résultat à `convertHtmlLabels`. Chargé juste après svgCompat : couleurs déjà résolues au moment de la conversion.
2. ✅ **`.drawio.svg` non touchés** : l'extension les obtient par le protocole embed (`xmlsvg` → `getEmbeddedSvg`), hors `exportSvg`. Vérifié dans le code de Draw.io et par test.
3. ℹ️ Diagramme avec formules (`mathEnabled`) : pas de conversion, MathJax compose après coup dans le HTML.
4. ✅ [test-webview.mjs](scripts/test-webview.mjs) : greffon `export-svg-text` attendu ; **recollage** par vrai Ctrl+V après vidage de `mxClipboard` (presse-papiers système seul) → cellules modifiables, pas une image ; **export** via `saveFn` → plus de `foreignObject` ni d'avertissement, gras présent, `content` embarqué ; **`getEmbeddedSvg`** garde ses `foreignObject`.

# v2026.9.0.29 — Copie : étiquettes HTML en texte SVG natif

1. ✅ **Cause** : Draw.io écrit les étiquettes HTML dans un `<foreignObject>` ; Word, PowerPoint, Inkscape ne le lisent pas et affichent le `<text>` de secours (brut, à gauche, sans `<hr>`).
2. ✅ **Nouveau [htmlLabelsToSvg.ts](drawio-custom-plugins/src/htmlLabelsToSvg.ts)** : chaque étiquette est rendue dans un conteneur invisible (Shadow DOM + `all:initial`, sinon les styles de l'éditeur — règles sur `p`, `box-sizing` — faussent couleur et position), relevée caractère par caractère (`Range.getClientRects`), puis remplacée par des `<text>` positionnés (police, taille, gras, italique, soulignement, couleur, ligne de base via `measureText`), des `<rect>` pour fonds et bordures (dont `<hr>`) et des `<image>` pour les `<img>`. Le groupe remplace le `<switch>`, dans le même parent : rotations et décalages conservés.
3. ✅ Branché dans `createSvg` de [copySelectionAsSvg.ts](drawio-custom-plugins/src/copySelectionAsSvg.ts) : copie seulement, l'export n'est pas touché.
4. ✅ [test-webview.mjs](scripts/test-webview.mjs) : bloc SysML (italique, gras, centré, `<hr>`) ajouté à la copie ; plus de `foreignObject`, `<text>` gras et italique présents. Vérifié dans Word (collage par automatisation → PDF) : rendu conforme.
5. ⏳ Limites : retour à la ligne figé (police de remplacement → fins de ligne possiblement décalées), puces de liste et rognage `overflow=hidden` non reproduits.

# v2026.9.0.28 — Copier = SVG, collage Word rétabli

1. ✅ **Cause du collage vide dans Word** (reproduite par automatisation de Word) : `writeImageToClipboard` de Draw.io écrit `text/html` (`<img src="data:image/svg+xml;base64,…">`) + `image/svg+xml`. Word lit le HTML en premier, ne charge pas l'image `data:` et colle un rectangle vide. Le SVG seul, ou SVG + `text/plain`, se colle parfaitement (image SVG native, ombre comprise).
2. ✅ **`ui.copySvg` déplacé de [svgCompat.ts](drawio-custom-plugins/src/svgCompat.ts) vers [copySelectionAsSvg.ts](drawio-custom-plugins/src/copySelectionAsSvg.ts)** et réécrit : `navigator.clipboard.write` direct avec `image/svg+xml` + `text/plain` (source SVG, reprise par [pasteSvgText.ts](drawio-custom-plugins/src/pasteSvgText.ts) au retour dans Draw.io, `content` garde les cellules). Plus de `text/html`. Thème clair toujours imposé.
3. ✅ **Avertissement « Text is not SVG - cannot display » retiré de la copie** (`addForeignObjectWarning` neutralisé le temps du `getSvg`, comme Draw.io le fait pour ses intégrations). L'export SVG le garde.
4. ✅ **« Copier en SVG » masqué** (`action.visible = false`) : menus Édition et clic droit. Le raccourci Ctrl+Alt+Maj+X reste et fait la même chose que Copier.
5. ✅ [test-webview.mjs](scripts/test-webview.mjs) : contexte avec droits presse-papiers, test 5 — « Copier » écrit `image/svg+xml` avec `content`, `text/plain` = source SVG, pas de `text/html`, pas d'avertissement, `copyAsSvg` invisible. Vérifié aussi en bout de chaîne : Chrome visible → presse-papiers Windows → `Range.Paste()` dans Word → PDF.

# v2026.9.0.27 — Draw.io v32.7.4

1. ✅ **Sous-module Draw.io v32.6.9 → v32.7.4** (`yarn update-drawio --to 32.7.4`), même version que l'amont hediet (`51ef13e`, qui ne touche que le sous-module). Ressources OK.
2. ✅ Points d'accroche vérifiés dans `app.min.js` : `getSvg` (17 paramètres, `theme` toujours 12e), `copySvg` (toujours `isDarkMode()`), `writeImageToClipboard`, `DiagramFormatPanel.addOptions`, `createFileData`, `addEmbedButtons`, `isEntryVisible`, `closeLibrary`, `enableNativeClipboard`.
3. ✅ `yarn build-extension`, `yarn build-plugins`, `yarn test-webview` (contrôle SVG compris) : OK.

# v2026.9.0.26 — SVG lisible hors navigateur, numéro de lot affiché

1. ✅ **Cause de « l'export SVG sans ombre »** : Draw.io écrit l'ombre en filtre CSS `style="filter: drop-shadow(light-dark(…) 2px 3px 2px)"`, que seul un navigateur lit. Word, Inkscape, LibreOffice l'ignorent.
2. ✅ **Cause du collage infidèle** : couleurs écrites en `light-dark(clair, sombre)` et `var(--ge-adaptive-bg, #ffffff)` dans `style`, non comprises hors navigateur ; de plus `EditorUi.copySvg` prend le thème **sombre** dès que VS Code l'est (`Editor.isDarkMode()`), d'où `color-scheme: dark` dans le SVG copié.
3. ✅ **Nouveau greffon [svgCompat.ts](drawio-custom-plugins/src/svgCompat.ts)**, enveloppe de `Graph.prototype.getSvg` : chaque `drop-shadow` CSS devient un `<filter>` SVG 1.1 (`feGaussianBlur` + `feOffset` + `feFlood` + `feComposite` + `feMerge`, région en `userSpaceOnUse` pour ne pas effacer les traits de hauteur nulle), partagé entre ombres identiques. Thème fixé (`light`/`dark`) : `light-dark()` résolu, `var()` résolu d'après les variables du bloc `<style>` du SVG (sinon repli), bloc `@supports` retiré. Thème `auto`/absent (fichiers `.drawio.svg`) : couleurs adaptatives conservées, seule l'ombre est convertie.
4. ✅ **`ui.copySvg` remplacé** : même code que l'amont, thème **clair imposé**. Couvre Ctrl+C, Copier (menu, clic droit) et « Copier en SVG ».
5. ✅ **Étiquette de version** ([Extension.ts](src/Extension.ts), `versionLabelFor`) : toujours le `buildNumber`, même en production (un VSIX installé tourne en mode Production). ℹ️ Écart volontaire avec la règle globale « 4 segments hors production seulement », sur demande de Frank : les utilisateurs publics verront aussi le numéro de lot.
6. ✅ [test-webview.mjs](scripts/test-webview.mjs) : greffon `svg-compat` attendu + contrôle du SVG (filtre présent, plus de `drop-shadow`, `light-dark`, `var(--ge-`, couleur de remplissage conservée). Vérifié aussi en thème sombre (`#121212` / `#ffffff`).
7. ⏳ Texte des étiquettes HTML : écrit en `<foreignObject>`, que Word et Inkscape n'affichent pas (ils prennent le `<text>` de repli, sans retour à la ligne ni mise en forme). Non traité.
8. ⏳ `copyImage` (copie PNG) prend aussi le thème sombre de VS Code. Non traité.

# v2026.9.0.25 — Reprise de l'amont hediet 1.18 : sécurité et Draw.io v32.6.9

1. ✅ **Mode restreint** ([package.json](package.json)) : `untrustedWorkspaces.supported` passe à `"limited"`, avec `restrictedConfigurations` = `customLibraries`, `libraryFolders` (absent chez hediet, ajouté car il lit aussi des fichiers locaux), `plugins`, `offline`, `online-url`. Description traduite ([package.nls.json](package.nls.json), [package.nls.fr.json](package.nls.fr.json)). Repris de hediet `211c603`.
2. ✅ **Relais du mode en ligne attaché à l'origine** ([DrawioClientFactory.ts](src/DrawioClient/DrawioClientFactory.ts), `getOnlineHtml`) : envoi vers l'origine de `online-url` uniquement, messages d'autres origines ignorés, CSP réduite au seul script à nonce. Repris de hediet `a7d4b73`.
3. ✅ **Sous-module Draw.io v31.4.2 → v32.6.9** (`yarn update-drawio --to 32.6.9`) : ressources OK, points d'accroche des greffons présents dans `app.min.js`, construction OK, `yarn test-webview` OK.
4. ✅ **`DRAWIO_SERVER_URL` + rappel d'erreur de `mxscript`** ([webview-content.html](src/DrawioClient/webview-content.html)) : modules chargés à la demande pris au bon endroit, plus de sablier infini en cas d'échec. Repris de hediet `b926b31`.
5. ⏳ Reste de l'amont non repris : export PNG de la page visible (`08f3b51`), menu Fichier Kennedy (`6290db4`), `svgAppearance` (`679bfbe`), éditeur intégré au Markdown, commande `export`. Dernier amont examiné : `54e7d70` (1.18.0).

# v2026.9.0.24 — Publication en une commande

1. ✅ **`npm run publier`** : [publier.mjs](scripts/publier.mjs) construit un `.vsix` (`--yarn --githubBranch main`) puis l'envoie au Marketplace et à Open VSX. Garde-fou CHANGELOG, `OVSX_PAT` exigé, `--dry-run`. `"private": true` ajouté.
2. ℹ️ Sans effet pour l'utilisateur : pas d'entrée CHANGELOG.

# v2026.9.0.23 — test de fumée de la webview

1. ✅ **Nouveau [test-webview.mjs](scripts/test-webview.mjs)** (`yarn test-webview`, après `yarn build-plugins`) : sert le vrai `webview-content.html` (mêmes marqueurs remplacés que `getOfflineHtml`), le vrai draw.io du sous-module et les vrais greffons construits, dans un navigateur piloté par `playwright-core` (Chrome installé, sinon Chromium de Playwright). Joue la poignée de main `configure → init → load`.
2. ✅ **Ce qu'il vérifie** : les 11 greffons s'annoncent (`pluginLoaded`) ; les actions `vscode.open`, `vscode.theme`, `properties` existent ; menu Fichier présent ; étiquette de version dans la barre de menus ; la forme chargée est dans le modèle et dans le XML réécrit ; aucune exception de page non rattrapée.
3. ℹ️ **Bruit amont écarté** : « OrgChart.Annotations.CanBeNullAttribute is already defined » (module défini à la fois dans `extensions.min.js` et `orgchart.min.js`). Présent en 31.4.2 comme en 32.3.0.
4. ✅ **Essai sur draw.io 32.3.0** (sous-module amené puis **remis en 31.4.2**) : test OK. Aucun greffon cassé. Limite : le test ne couvre ni le rendu visuel ni les boîtes de dialogue.
5. ✅ Ajouté à [test.yml](.github/workflows/test.yml) après `yarn build` (Chrome préinstallé sur les exécuteurs GitHub).
6. ⏳ Pas encore de mise à jour automatique (PR hebdomadaire) : à décider.

# v2026.9.0.22 — préparation de la publication

1. ✅ **Version publique passée à `2026.9.0`** ([package.json](package.json)). La courante était `2026.8.1` et on est en **septembre** : la règle calver impose `ANNÉE.MOISDUJOUR.0`, donc l'incrément repart à 0 — pas de `2026.8.2`. Lot interne `2026.9.0.22`, compteur qui ne repart jamais à zéro.
2. ✅ **[CHANGELOG.md](CHANGELOG.md) : section `[2026.9.0] - 2026-09-06`** (Added / Fixed / Changed), résumé des lots .18 → .21 : les trois options d'affichage en réglages **et** en cases du panneau de droite, la chaîne d'intégration du sous-module, le rechargement parasite supprimé, les bibliothèques qui s'affichaient décochées, Draw.io v31.4.2. Lien de release ajouté en pied de fichier.
3. ✅ **[README.md](README.md) : nouvelle section « Display options »** placée avant « Themes » — tableau des trois réglages avec leur préfixe complet, et le fait qu'ils existent aussi en cases dans **Diagramme → Options**, appliquées à chaud et écrites dans les réglages. Rubrique « What changed in this fork » complétée, mention Draw.io corrigée de v31.3.2 en **v31.4.2**.
4. ✅ **Contrôle des traductions, les deux niveaux** : `l10n.t` parcouru dans `src/` → **42 chaînes, 42 traduites, 0 clé morte** ; `package.nls.json` / `package.nls.fr.json` → **73 clés, 0 manquante en FR, 0 clé morte**, et chaque `%clé%` du manifeste existe bien dans le dictionnaire (0 libellé non résolu). C'est ce dernier contrôle qui manquait au lot .18 et faisait **disparaître** les réglages en français.
5. ℹ️ **Les descriptions des cases du panneau restent dans le greffon**, en langue de base et en français ([displayOptions.ts](drawio-custom-plugins/src/displayOptions.ts)) : une webview n'a pas accès à `l10n.t`, et le dictionnaire de Draw.io ne porte que les trois titres. Rien à traduire ailleurs pour ce lot.
6. ✅ **Contrôle des ressources du sous-module** (`yarn check-drawio`) : sous-module à jour en **31.4.2**, dernière publiée en amont ; tous les chemins cités par [webview-content.html](src/DrawioClient/webview-content.html) et [.vscodeignore](.vscodeignore) existent réellement.
7. ✅ **Contrôle du manifeste avant envoi** : `publisher` = **`electropol-fr`** (le bon compte), icône présente, `engines.vscode ^1.73.0`, catégories, dépôt, licence, bannière et mots-clés en place. `A Examiner/**` et `Archives/**` sont exclus du paquet ([.vscodeignore:78-79](.vscodeignore#L78-L79)) tout en restant versionnés.
8. ✅ **L'étiquette de version de l'éditeur est conforme** ([Extension.ts:176-188](src/Extension.ts#L176-L188)) : en production l'utilisateur ne voit que `v2026.9.0` ; le numéro à quatre segments n'apparaît qu'en développement.
9. ✅ Build extension + greffons (webpack production) et `tsc --noEmit` sur les deux projets : 0 erreur hors `node_modules`.
10. ⏳ **Pas de VSIX et aucune publication dans ce lot.** Le paquet ne se construit que sur demande expresse, et `vsce publish` attend l'accord explicite de Frank dans la conversation — une version prête n'en tient pas lieu.

# v2026.8.1.21 — le rechargement parasite et les cases décochées

1. ✅ **Cause du rechargement trouvée : le drapeau n'était pas lu par le bon objet.** `Config.getDiagramConfig` fabrique un **nouveau** `DiagramConfig` à chaque appel ([Config.ts](src/Config.ts)) : celui qui armait le drapeau ([DrawioEditorService.ts:140](src/DrawioEditorService.ts#L140), via `DrawioEditor`) n'était pas celui que consultait l'`autorun` ([DrawioClientFactory.ts:37](src/DrawioClient/DrawioClientFactory.ts#L37)). Le drapeau restait donc invisible et la webview se rechargeait à chaque clic.
2. ✅ **L'état passe sur le `Config` global**, seul objet partagé, et devient une **date** plutôt qu'un booléen : plusieurs diagrammes ouverts font autant d'`autorun`, et un drapeau à consommation unique n'aurait épargné que le premier. `markDisplayOptionUpdate()` horodate, `isDisplayOptionUpdating` répond vrai pendant une seconde. `DiagramConfig` ne fait plus que déléguer.
3. ✅ **L'`autorun` ne désarme plus rien** ([DrawioClientFactory.ts](src/DrawioClient/DrawioClientFactory.ts)) : la fenêtre de temps se referme d'elle-même.
4. ✅ **Info-bulle explicative sur les trois cases** ([displayOptions.ts](drawio-custom-plugins/src/displayOptions.ts)) : `BaseFormatPanel.createOption` met le libellé lui-même en `title`, ce qui n'apprend rien. Le cinquième argument (`fn(div)`) sert à reposer le `title` sur le conteneur **et sur ses enfants** — la case et le libellé portent chacun le leur.
5. ℹ️ **Les descriptions vivent dans le greffon**, en langue de base et en français, choisies sur `mxLanguage`. Le dictionnaire de Draw.io ne connaît que les trois titres, sans texte explicatif, et un greffon de webview n'a pas accès à `l10n.t` de VS Code. Textes repris de [package.nls.json](package.nls.json) / [package.nls.fr.json](package.nls.fr.json), pour que la page des paramètres et le panneau disent la même chose.
6. ✅ **Cause des bibliothèques décochées trouvée dans notre propre greffon.** Pour éviter un double affichage, [libraryPreview.ts](drawio-custom-plugins/src/libraryPreview.ts) vidait `sidebar.customEntries` le temps de construire le dialogue. Or c'est pendant cette construction que `MoreShapesDialog` coche les cases, par `sidebar.isEntryVisible(id)` ([Dialogs.js:15277](drawio/src/main/webapp/js/diagramly/Dialogs.js#L15277)) — et cette fonction cherche justement l'entrée dans `customEntries`. Vidé, elle répondait « non » pour **toutes** nos bibliothèques.
7. ✅ **Conséquence corrigée du même coup : la désinstallation en deux passages.** Le bouton « Appliquer » reconstruit la liste des bibliothèques à partir des cases ([Dialogs.js:15455](drawio/src/main/webapp/js/diagramly/Dialogs.js#L15455)) ; une case affichée décochée à tort désinstallait donc la bibliothèque au premier passage, et il fallait cocher puis décocher pour retomber sur ses pieds.
8. ✅ **Correctif** : `isEntryVisible` est enveloppée le temps de la construction et voit la vraie liste. Le remplacement est retiré ensuite — par `delete` quand la fonction venait du prototype, pour ne pas figer sur l'instance une version qu'un autre greffon remplacerait plus tard.
9. ✅ Build extension + greffons (webpack production) et `tsc --noEmit` sur les deux projets : 0 erreur hors `node_modules`.
10. ℹ️ Pas de VSIX construit dans ce lot (règle : artefact seulement sur demande expresse).

# v2026.8.1.20 — les trois options d'affichage passent dans le panneau de droite

1. ✅ **Trois cases à cocher ajoutées dans « Diagramme > Options »** (panneau de droite), à la suite des cases natives : « Icônes de lien », « Icônes d'info-bulle », « Afficher la poignée de connexion ». Nouveau greffon [displayOptions.ts](drawio-custom-plugins/src/displayOptions.ts), branché dans [index.ts](drawio-custom-plugins/src/index.ts). Le point d'accroche est `DiagramFormatPanel.prototype.addOptions` ([Format.js:8474](drawio/src/main/webapp/js/grapheditor/Format.js#L8474)) ; le panneau étant reconstruit à chaque rafraîchissement, le remplacement du prototype suffit.
2. ✅ **Aucune chaîne écrite en dur** : les trois libellés existent déjà dans le dictionnaire de Draw.io et y sont traduits en français (`linkIcons`, `tooltipIcons`, `cfgShowConnectHandle`). Rien à ajouter dans nos fichiers de traduction pour ce lot.
3. ✅ **Basculement à chaud, sur les deux niveaux qu'il faut.** `Editor.showLinkIcons` et `Editor.showTooltipIcons` ne sont lus qu'à l'initialisation, puis recopiés dans `graph.*` ([EditorUi.js:15099-15100](drawio/src/main/webapp/js/diagramly/EditorUi.js#L15099-L15100)) — c'est `graph.*` que le rendu consulte. Le greffon écrit donc les deux, puis appelle `graph.refresh()` pour ne pas attendre le survol suivant. `showConnectHandle` échappe à cette recopie : `Graph.isConnectHandleEnabled` relit `Editor.showConnectHandle` à chaque appel, une seule écriture suffit.
4. ✅ **Le choix est persistant** : chaque bascule remonte à l'extension (`setDisplayOption`, nouvel événement dans [types.d.ts](drawio-custom-plugins/src/types.d.ts) et [CustomizedDrawioClient.ts](src/DrawioClient/CustomizedDrawioClient.ts)) qui écrit le réglage VS Code correspondant. Cases du panneau et page des paramètres restent donc d'accord dans les deux sens.
5. ✅ **Sans recharger la webview.** Les trois réglages sont des dépendances de l'`autorun` qui reconstruit le HTML ([DrawioClientFactory.ts](src/DrawioClient/DrawioClientFactory.ts)) : sans précaution, chaque clic aurait rechargé l'éditeur (perte de position, clignotement). Nouveau drapeau `isDisplayOptionUpdating` ([Config.ts](src/Config.ts)) qui laisse l'`autorun` tourner mais saute le remplacement du HTML — même procédé que `isResizeImageUpdating`, déjà en place pour la case « redimensionner les images ».
6. ℹ️ **Le drapeau n'est armé que si la valeur change vraiment.** `setDisplayOption` compare avant d'écrire : sur une écriture sans changement, VS Code ne notifie pas, l'`autorun` ne tourne pas, et un drapeau resté armé aurait avalé le rechargement légitime suivant.
7. ℹ️ **Portée d'écriture inchangée** : `VsCodeSetting.set` vise le niveau où le réglage est déjà défini, sinon le niveau global — pas de `.vscode/settings.json` créé au premier clic.
8. ✅ Build extension + greffons (webpack production) et `tsc --noEmit` sur les deux projets : 0 erreur hors `node_modules`.
9. ℹ️ Pas de VSIX construit dans ce lot (règle : artefact seulement sur demande expresse).

# v2026.8.1.19 — les trois réglages d'affichage étaient invisibles en français

1. ✅ **Cause trouvée : ce n'était pas un défaut de manifeste mais une traduction manquante.** Les trois entrées du lot précédent portent des libellés indirects (`%configuration.showLinkIcons.title%`…). Les clés existaient dans [package.nls.json](package.nls.json) mais **pas** dans [package.nls.fr.json](package.nls.fr.json) : sur une interface en français, VS Code ne résout plus le libellé et **les réglages ne se trouvent pas** dans la page des paramètres.
2. ✅ **Les six clés sont traduites** ([package.nls.fr.json](package.nls.fr.json)) : « Afficher les icônes de lien », « Afficher les icônes de bulle d'aide », « Afficher la poignée de connexion », avec leurs descriptions.
3. ℹ️ **Correction de la règle « traductions avant publication » pour ce cas précis** : un libellé de manifeste absent du dictionnaire de la langue active ne dégrade pas l'affichage, il **fait disparaître le réglage**. Une nouvelle entrée `package.nls.json` doit donc être traduite dans le même lot, contrairement aux chaînes d'interface (`l10n.t`) qui, elles, retombent proprement sur la langue de base.
4. ✅ Contrôle automatique des deux dictionnaires : 0 clé manquante, 0 clé morte.

# v2026.8.1.18 — trois options d'affichage natives, chaîne d'intégration du sous-module, Draw.io v31.4.2

1. ✅ **Trois options d'affichage de Draw.io exposées**, toutes à `false` par défaut : `showLinkIcons` (icône de lien permanente sur les formes qui portent un lien), `showTooltipIcons` (marqueur permanent sur les formes qui ont une bulle d'aide), `showConnectHandle` (poignée de connexion — la flèche bleue — sur la forme sélectionnée). Le code natif était déjà là (`Editor.js:3001-3051` lit ces clés dans la configuration) : il ne manquait que le pont.
2. ✅ Pont complet : trois `VsCodeSetting` dans [Config.ts](src/Config.ts) (section « Display Icons »), trois lignes dans la configuration passée au client **et** trois dépendances dans l'`autorun` de rechargement ([DrawioClientFactory.ts](src/DrawioClient/DrawioClientFactory.ts)), trois champs facultatifs dans [DrawioTypes.ts](src/DrawioClient/DrawioTypes.ts), trois entrées de manifeste dans la section « Thème et styles » ([package.json](package.json)) avec leurs libellés en langue de base ([package.nls.json](package.nls.json)).
3. ✅ **Chaîne d'intégration du sous-module Draw.io** : nouveau script [update-drawio.mjs](scripts/update-drawio.mjs), exposé en `yarn check-drawio` (ne modifie rien) et `yarn update-drawio` (met à jour ; `--to X.Y.Z` pour viser une version précise). Il relève la dernière étiquette `vX.Y.Z` publiée en amont — triée **par numéro**, pas alphabétiquement, et les étiquettes de test écartées —, refuse d'agir si le sous-module porte des modifications locales, puis sort la version voulue.
4. ✅ **Le vrai apport du script est le contrôle des ressources.** La webview hors ligne charge une liste de fichiers écrite à la main ([webview-content.html](src/DrawioClient/webview-content.html)) et le paquet garde une liste d'exclusions ([.vscodeignore](.vscodeignore)) : une version amont qui renomme ou déplace un bundle **passe la construction sans erreur** et ne casse qu'à l'exécution. Le script relit les deux fichiers et vérifie que chaque chemin cité existe réellement dans le sous-module ; sortie en échec (code 1) et liste des manquants sinon.
5. ✅ **Sous-module amené de v31.3.2 à v31.4.2** (dernière publiée). Contrôle des ressources : aucun chemin manquant. Les points d'accroche de nos greffons (`MoreShapesDialog`, `pickLibrary`, `addLibraryEntries`, `libFileInputElt`, `saveLocalFile`, `App.MODE_DEVICE`, `App.MODE_BROWSER`) sont tous encore présents dans `app.min.js`.
6. ℹ️ **Ce qui a bougé en amont** entre les deux versions, dans les fichiers que nous détournons : `Dialogs.js` (+152 lignes, mais uniquement `ConnectionPointsDialog` — `MoreShapesDialog` est intact) et `Editor.js` (+123). Aucun de nos greffons n'est concerné.
7. ✅ Build extension + greffons (webpack production) et `tsc --noEmit` : 0 erreur hors `node_modules`.
8. ℹ️ Pas de VSIX construit dans ce lot (règle : artefact seulement sur demande expresse).
9. ⏳ Les libellés des trois nouveaux réglages restent en **langue de base** : traduction FR au lot d'avant publication.

# v2026.8.1.17 — traductions FR, passage en 2026.8.1, changelog et readme

1. ✅ **Toutes les chaînes de l'interface sont traduites.** Les 6 chaînes laissées en langue de base par les lots 2026.8.0.9 et .14 sont entrées dans [bundle.l10n.fr.json](l10n/bundle.l10n.fr.json) : « Bibliothèque de formes », « Ouvrir la bibliothèque », « Enregistrer la bibliothèque », « Exporter », « Impossible de lire le fichier de bibliothèque « {0} » ! », « « {0} » n'est pas une bibliothèque de formes ! ».
2. ✅ **Réglage `libraryFolders` traduit** ([package.nls.fr.json](package.nls.fr.json)) : titre « Dossiers de bibliothèques » et description complète, catégorie par dossier comprise.
3. ✅ **Contrôle automatique des deux dictionnaires** : un script parcourt `src/` et relève tous les appels `l10n.t(...)` — **42 chaînes trouvées, 42 traduites, 0 clé morte**. Côté manifeste, `package.nls.json` et `package.nls.fr.json` ont exactement les mêmes clés.
4. ✅ **Version publique passée à 2026.8.1** ([package.json](package.json)), lot interne `2026.8.1.17`. Même mois que la version courante, donc incrément simple (règle calver).
5. ✅ **L'étiquette de version redevient conforme à la règle des deux numéros** ([Extension.ts](src/Extension.ts), `versionLabelFor`) : le numéro de lot n'apparaît **plus en production**, l'utilisateur final ne voit que `v2026.8.1`. Hors production (F5, extension de développement) le numéro à quatre segments reste affiché. ⚠️ Ceci annule l'écart assumé au lot 2026.8.0.10, qui prévoyait lui-même « à remettre en état avant publication ».
6. ✅ **[CHANGELOG.md](CHANGELOG.md) : section `[2026.8.1] - 2026-08-27`** (Added / Fixed / Changed) résumant les lots 2026.8.0.7 → .16 : dossiers de bibliothèques, aperçu dans « + de formes », ouverture et enregistrement par les boîtes de VS Code, exports qui écrivent enfin un fichier, copie et collage SVG, Ctrl+S en une fois, bibliothèques fantômes, sous-module Draw.io v31.3.2. Lien de release ajouté.
7. ✅ **[README.md](README.md)** : nouvelle section « Shape libraries » (réglage `libraryFolders` avec exemple, catégorie par dossier, étoile, case à cocher persistante, aperçu, ouverture et enregistrement) et rubrique « What changed in this fork » complétée (bibliothèques, boîtes natives, copie/collage SVG, numéro de version).
8. ✅ Build extension + greffons (webpack production) et `tsc --noEmit` : 0 erreur hors `node_modules`.
9. ℹ️ Pas de VSIX construit dans ce lot (règle : artefact seulement sur demande expresse). Publication non lancée : elle attend l'accord explicite de Frank.

# v2026.8.0.16 — une catégorie par dossier dans « + de formes »

1. ✅ **Le titre « Library Folders » disparaît.** Toutes les bibliothèques des dossiers configurés étaient entassées dans une seule catégorie portant ce nom ([simpleDrawioLibrary.ts](src/DrawioClient/simpleDrawioLibrary.ts)). Elles sont maintenant réparties en **une catégorie par dossier**, dont le titre est le **nom du dossier** ; les fichiers posés à la racine d'un dossier configuré vont sous le nom de ce dossier.
2. ✅ **Chaque bibliothèque sait d'où elle vient** : le parcours des dossiers ([Config.ts](src/Config.ts)) attache à chaque entrée le dossier qui la contient (`group` : adresse complète + nom affiché, nouveau champ facultatif de `DrawioLibraryData` dans [DrawioTypes.ts](src/DrawioClient/DrawioTypes.ts)). L'adresse complète sert de clé : deux dossiers de même nom dans deux racines différentes restent **deux catégories distinctes**.
3. ✅ **Deux dossiers homonymes ne donnent plus deux titres identiques** : quand un nom revient, le titre remonte d'un cran dans le chemin (`Formes/Électronique`). Sinon le nom seul est affiché.
4. ℹ️ **Les identifiants d'entrée ne bougent pas** (`libraryFolder/chemin/nom`) : c'est la clé sous laquelle Draw.io retient les cases cochées d'une session à l'autre. Seul l'affichage change, les bibliothèques déjà cochées le restent.
5. ✅ Description du réglage `libraryFolders` mise à jour en langue de base ([package.nls.json](package.nls.json)) : la catégorie par dossier y est annoncée. Traduction FR au lot d'avant publication.
6. ✅ Build extension (webpack production) et `tsc --noEmit` : 0 erreur hors `node_modules`. Greffons inchangés, non reconstruits.
7. ℹ️ Pas de VSIX construit dans ce lot (règle : artefact seulement sur demande expresse).

# v2026.8.0.15 — menu retiré, aperçu des bibliothèques dans « + de formes »

1. ✅ **Menu « Nouvelle bibliothèque… » retiré** du menu Fichier ([menu-entries.ts](drawio-custom-plugins/src/menu-entries.ts)) : depuis le lot précédent, « Ouvrir une bibliothèque depuis → Périphérique » couvre le besoin, et l'enregistrement d'une bibliothèque retombe de toute façon sur la boîte de VS Code. L'action `vscode.newLibrary` est supprimée avec son entrée.
2. ✅ **Cause du « l'aperçu ne fonctionne pas » trouvée.** La boîte « Plus de formes » sait remplir son panneau de deux façons : une image toute faite (`entry.image`) ou un habillage qui dessine lui-même (`entry.imageCallback`, `Dialogs.js:15305-15320`). Mais elle recopie les sections venues de la configuration — donc **toutes nos bibliothèques** — en ne gardant que `id`, `title`, `desc` et `preview` (`Dialogs.js:15203-15223`) : `imageCallback` est **jeté**, et comme nos entrées n'ont pas d'image, le panneau reste vide.
3. ✅ **Nouveau greffon [libraryPreview.ts](drawio-custom-plugins/src/libraryPreview.ts)** : il remplace la fonction globale `MoreShapesDialog`, reconstruit nos sections avec un `imageCallback` qui dessine les formes (`ui.addLibraryEntries`, le même code que la barre latérale), puis les passe par le **troisième argument** du dialogue — le seul chemin où les entrées sont recopiées telles quelles. Les sections d'origine sont neutralisées le temps de la construction, sinon elles apparaîtraient deux fois.
4. ✅ Vaut pour les **deux** sortes : les bibliothèques des dossiers configurés (`libraryFolders`) et celles du réglage `customLibraries`. Une bibliothèque désignée par une adresse n'est téléchargée qu'au moment où on la regarde ; au-delà de **300 formes**, l'aperçu s'arrête et annonce le reste, pour ne pas figer la fenêtre.
5. ✅ Build extension + greffons (webpack production) et `tsc --noEmit` : 0 erreur hors `node_modules`.
6. ℹ️ Pas de VSIX construit dans ce lot (règle : artefact seulement sur demande expresse).

# v2026.8.0.14 — ouvrir une bibliothèque depuis un fichier, dossiers de bibliothèques

1. ✅ **Cause du « la deuxième fois, rien n'apparaît » trouvée.** `App.pickLibrary` en mode Périphérique garde son sélecteur de fichier caché dans `ui.libFileInputElt` et le remet à neuf **sur place** (`input.type=''; input.type='file'; input.value='';`, `App.js:5028-5175`). Dans une webview VS Code ce recyclage ne rend plus rien au second passage : la boîte s'ouvre, le fichier est choisi, **aucune donnée n'arrive** — la bibliothèque s'ajoute vide. Exactement ce que décrit Frank.
2. ✅ **L'ouverture passe maintenant par VS Code.** Le greffon [libraryStorage.ts](drawio-custom-plugins/src/libraryStorage.ts) détourne `pickLibrary(MODE_DEVICE)` et demande `pickLibraryFile` à l'extension ; [DrawioEditorService.ts](src/DrawioEditorService.ts) ouvre la vraie boîte `showOpenDialog` (filtrée sur `.xml`, positionnée sur le premier dossier de bibliothèques configuré), lit le fichier et renvoie son XML ; le greffon construit la `LocalLibrary` et l'ouvre, après avoir retiré le drapeau « déjà chargée ». Répétable autant de fois qu'on veut, aucun élément caché à recycler.
3. ✅ **Nouveau réglage `libraryFolders`** ([package.json](package.json), [Config.ts](src/Config.ts)) : liste de dossiers **parcourus récursivement** (8 niveaux, dossiers cachés et `node_modules` sautés) à la recherche des `.xml` contenant `<mxlibrary>`. `${workspaceFolder}` accepté, comme pour les autres chemins de l'extension.
4. ✅ **Ces bibliothèques apparaissent dans « + de formes »** sous le nom du fichier sans extension, suivi d'une **★** ([simpleDrawioLibrary.ts](src/DrawioClient/simpleDrawioLibrary.ts), [DrawioClientFactory.ts](src/DrawioClient/DrawioClientFactory.ts)). Elles empruntent le mécanisme `libraries` de la configuration de Draw.io : **même comportement que les autres jeux de formes** — case à cocher, décochable, et l'état coché **survit au rechargement** (Draw.io l'écrit lui-même dans ses réglages, relayés vers le stockage de l'extension). Le contenu part déjà lu (`lib.data`), donc aucun accès réseau et aucun fichier à servir.
5. ✅ **Les copies vont dans le dossier voulu** : une bibliothèque enregistrée se reconnaît à sa racine `<mxlibrary>` ([localFileSave.ts](drawio-custom-plugins/src/localFileSave.ts)) et la boîte d'enregistrement s'ouvre alors sur le premier dossier de bibliothèques configuré, avec le libellé « Save Library ». Pas de drapeau à suivre au travers des enregistrements asynchrones. Le menu **Nouvelle bibliothèque…** reste en place pour tout le reste.
6. ✅ Modifier le réglage **recharge la webview** : dépendance ajoutée à l'`autorun` de [DrawioClientFactory.ts](src/DrawioClient/DrawioClientFactory.ts).
7. ℹ️ **Pourquoi ce chemin plutôt que la branche `S` du bureau** (piste laissée au lot 2026.8.0.12) : la configuration `libraries` existe déjà, elle est persistée par Draw.io lui-même et elle donne gratuitement la case à cocher demandée. Réimplémenter `loadDesktopLib` aurait obligé à réécrire aussi la persistance.
8. ✅ Build extension + greffons (webpack production) et `tsc --noEmit` : 0 erreur hors `node_modules`.
9. ⏳ Nouvelles chaînes laissées en **langue de base** (anglais) : réglage `libraryFolders` et libellés des boîtes de bibliothèque — traduction au lot d'avant publication.
10. ℹ️ Pas de VSIX construit dans ce lot (règle : artefact seulement sur demande expresse).

# v2026.8.0.13 — bibliothèque fermée : le menu pour la rouvrir n'existait pas

1. ✅ **Cause réelle du défaut trouvée, sans attendre le journal.** Draw.io n'ajoute ses deux sous-menus de bibliothèque au menu Fichier que si l'adresse porte `libraries=1` (`Menus.js:5628-5633`, dans la branche `embed == '1'`). La webview ne passe pas ce paramètre ([webview-content.html:132-148](src/DrawioClient/webview-content.html#L132-L148)) : **ni « Nouvelle bibliothèque » ni « Ouvrir une bibliothèque depuis » n'étaient affichés**. La première avait déjà été remise à la main dans [menu-entries.ts](drawio-custom-plugins/src/menu-entries.ts) ; **la seconde manquait toujours**. Une bibliothèque fermée par sa croix n'avait donc plus aucun chemin de retour — exactement « une fois installée puis supprimée, plus moyen de la remettre ».
2. ✅ **Sous-menu « Ouvrir une bibliothèque depuis » ajouté** au menu Fichier, sous « Nouvelle bibliothèque », avec ses deux entrées **Périphérique…** (`pickLibrary(App.MODE_DEVICE)`, sélecteur de fichier) et **Navigateur…** (`MODE_BROWSER`). Les libellés reprennent les clés du dictionnaire de Draw.io (`openLibraryFrom`, `device`, `browser`), déjà traduites : rien à traduire.
3. ℹ️ **Pourquoi la liste du menu est coupée en deux** : un sous-menu ne peut pas figurer dans `addMenuItems`, il s'ajoute par `addSubmenu`, qui écrit à la suite. Les entrées sont donc posées en deux fois pour garder « Enregistrer » / « Enregistrer sous » après le sous-menu.
4. ✅ Types du greffon complétés ([drawio-types.d.ts](drawio-custom-plugins/src/drawio-types.d.ts)) : `App.MODE_BROWSER`, `ui.pickLibrary`, `ui.menus.put`, constructeur `Menu`.
5. ✅ Build extension + greffons et `tsc --noEmit` : 0 erreur hors `node_modules`. Paquet **2026.8.0.13** construit et installé.
6. ℹ️ Le journal des gestes de bibliothèque du lot précédent est **conservé** le temps de la vérification ; à retirer une fois l'item clos.

# v2026.8.0.12 — bibliothèques : drapeau oublié à la fermeture, et journal des gestes

1. ✅ **Drapeau « déjà chargée » nettoyé à la fermeture** ([libraryStorage.ts](drawio-custom-plugins/src/libraryStorage.ts)). `EditorUi.closeLibrary` (v31.3.2, `EditorUi.js:4571`) retire l'entrée de la barre latérale (`removeLibrarySidebar`) mais **oublie `ui.loadedLibraries`**, la liste de ce qui a déjà été chargé. Or `App.loadLibraries` refuse toute bibliothèque dont le drapeau est posé (`App.js:6692`), **sans le moindre message**. Remettre la même bibliothèque dans la même session ne faisait donc rien. Le drapeau est maintenant retiré.
2. ✅ **Journal des gestes de bibliothèque** : `pickLibrary`, `loadLibrary`, `libraryLoaded`, `saveLibrary` et `closeLibrary` écrivent nom, empreinte et type de fichier dans « Drawio Integration Log », ainsi que la liste des bibliothèques retenue dans les réglages avant et après chaque fermeture. `ui.handleError` est également journalisé (message + d'où il part) : les boîtes de Draw.io ne laissaient aucune trace, impossible autrement de savoir laquelle dit « le fichier existe déjà ».
3. ℹ️ **Ce que le journal a déjà appris.** Le geste de Frank est **Fichier → Nouvelle bibliothèque…** : le journal montre `saveLocalFile filename: "Bibliothèque sans nom.xml"`, donc une bibliothèque **de l'appareil** (`LocalLibrary`, empreinte préfixée `F`) — et non du **navigateur** (`StorageLibrary`, préfixe `L`), qui était l'hypothèse du lot v2026.8.0.10. Les réglages enregistrés le confirment : `customLibraries` ne contient que `L.scratchpad`, tandis que `collapsedLibraries` garde les traces `Ffont awesome` et `FBibliothèque sans nom.xml`.
4. ℹ️ **Conséquence à connaître** : Draw.io ne retient **jamais** une bibliothèque de l'appareil d'une session à l'autre (`libraryLoaded` saute `mxSettings.addCustomLibrary` pour `LocalLibrary`, et `loadLibraries` n'a pas de branche `F`). Seule l'application de bureau sait les recharger, par une branche `S` qui appelle `loadDesktopLib`. Si Frank veut que ses bibliothèques de fichiers survivent au rechargement, c'est cette branche qu'il faudra implémenter côté extension — travail séparé, à décider.
5. ✅ Build extension + greffons et `tsc --noEmit` : 0 erreur hors `node_modules`. Paquet **2026.8.0.12** construit et installé.

# v2026.8.0.11 — nom du VSIX avec le numéro de lot, étiquette de version à toute épreuve

1. ✅ **Le VSIX porte désormais le numéro de lot** (nouveau [scripts/package-vsix.mjs](scripts/package-vsix.mjs), appelé par `package-extension-stable` et `-preRelease`) : `drawio-diagrams-editor-2026.8.0.11.vsix` au lieu de `...-2026.8.0.vsix`. Deux paquets d'un même mois se distinguent au premier coup d'œil, et on ne peut plus tester un ancien paquet en croyant tester le nouveau. Le nom du fichier de sortie est donné **relatif** : le chemin du projet contient des espaces et `npx` est lancé par le shell, qui recolle les arguments sans les protéger (`Invalid version VS`).
2. ℹ️ **Pourquoi le lot v2026.8.0.10 ne changeait rien** : le paquet construit dans le projet n'était pas celui **installé** dans VS Code. L'extension installée datait de 15:47 et portait encore `buildNumber 2026.8.0.9`. Construire un `.vsix` ne remplace pas l'extension : il faut l'installer (`code --install-extension`) puis **recharger la fenêtre**. Fait dans ce lot.
3. ✅ **Étiquette de version : mesure et repli** ([versionLabel.ts](drawio-custom-plugins/src/versionLabel.ts)). Le journal de l'extension prouve que le greffon **se charge bien** (`pluginLoaded: version-label`) et que le thème de Frank est **kennedy** ; l'étiquette était donc posée mais invisible — les conteneurs de barre de menus coupent ce qui dépasse (`overflow:hidden`) et la barre est encore remaniée après le chargement des greffons (mode compact, déplacement des boutons). Le greffon mesure maintenant l'étiquette 1,5 s après l'avoir posée : si elle n'occupe aucun pixel visible, elle bascule sur un affichage **flottant épinglé en haut à droite**, qui ne dépend d'aucun thème. Dans tous les cas la position retenue est écrite dans le journal.
4. ✅ Build extension + greffons (webpack production) et `tsc --noEmit` : 0 erreur hors `node_modules`. Paquet construit **et installé** (2026.8.0.11).

# v2026.8.0.10 — numéro de version dans les deux thèmes, collage SVG venu d'ailleurs, bibliothèques fantômes

1. ✅ **Numéro de version visible dans les deux thèmes** ([versionLabel.ts](drawio-custom-plugins/src/versionLabel.ts)). L'étiquette était accrochée à `ui.menubarContainer`, qui n'est la barre réellement visible que dans le thème **min** : `Minimal.js` reconstruit toute la barre et remplace ce champ par son propre conteneur de boutons. Dans **kennedy**, `menubarContainer` est le grand bandeau de 60 px et la rangée visible est `ui.menubar.container`. Le greffon choisit désormais le parent selon `Editor.currentTheme`, avec une marge automatique qui pousse l'étiquette à droite, et se raccroche après chaque changement de thème (Draw.io reconstruit alors la barre).
2. ✅ **Version ET numéro de lot affichés en permanence** ([Extension.ts](src/Extension.ts), `versionLabelFor`) : la fonction ne montrait le `buildNumber` que hors production, donc un VSIX installé n'affichait que `v2026.8.0`. ⚠️ **Écart assumé à la règle des deux numéros** (« l'interface affiche le numéro à quatre segments seulement hors production ») : demande expresse de Frank. À remettre en état avant publication si l'utilisateur final ne doit voir que le numéro public.
3. ✅ **Coller un SVG venu de Kablix** (nouveau greffon [pasteSvgText.ts](drawio-custom-plugins/src/pasteSvgText.ts)). Cause trouvée dans le code de Kablix : sa copie vectorielle dépose le dessin en deux exemplaires, `image/svg+xml` **et** le même SVG en `text/plain`. Or Draw.io renonce à lire l'image dès qu'une saveur texte est présente (`installImagePasteHandler` : `if (!consumed && !containsText)`), et Chromium n'expose jamais `image/svg+xml` sur l'événement `paste` lui-même. D'où la longue étiquette de texte. Inkscape marchait (aucune saveur texte), Draw.io aussi (son `text/html` porte le SVG en `data:`). Le greffon intercepte le collage **en phase de capture** sur `graph.container`, reconnaît un document SVG complet et l'importe comme image ; l'attribut `content` éventuel est relu par `importFiles`, donc un dessin venu de Draw.io reste modifiable.
4. ℹ️ Une étiquette en cours d'édition n'est jamais interceptée : coller la source d'un SVG comme texte reste possible.
5. ✅ **Bibliothèque supprimée puis impossible à réimporter** (« le fichier existe déjà ») — deux causes, corrigées toutes les deux :
    1. ✅ La croix de la barre latérale (`EditorUi.closeLibrary`) ne retire que l'entrée affichée et son empreinte dans les réglages ; la **copie rangée** dans le stockage du navigateur, elle, reste. Dans un navigateur ordinaire un écran liste ces fichiers ; dans VS Code cet écran n'existe pas, donc le fichier devient introuvable mais son nom reste pris. Nouveau greffon [libraryStorage.ts](drawio-custom-plugins/src/libraryStorage.ts) : la copie rangée est effacée en même temps que l'entrée. Le bloc-notes (`.scratchpad`) est épargné, il se referme et se rouvre.
    2. ✅ **Vrai défaut du pont de stockage** ([webview-content.html](src/DrawioClient/webview-content.html)) : le faux `localStorage` de la webview relayait les écritures vers l'extension mais **pas les suppressions** — `removeItem` effaçait la clé en mémoire seulement. Toute clé supprimée revenait au rechargement, d'où des bibliothèques fantômes. La suppression est désormais renvoyée par `updateLocalStorage`.
6. ⚠️ Correctif de l'item 5 établi par lecture du code (`StorageLibrary`, `StorageFile.deleteFile`, `mxSettings.removeCustomLibrary`) et non par reproduction : il suppose une bibliothèque rangée en mode **navigateur**. Si le défaut persiste avec une bibliothèque importée depuis un **fichier de l'appareil**, le dire — le chemin de code est différent.
7. ✅ Build extension + greffons (webpack production) et `tsc --noEmit` : 0 erreur hors `node_modules`.
8. ℹ️ Pas de VSIX construit dans ce lot (règle : artefact seulement sur demande expresse).

# v2026.8.0.9 — version dans la barre de menus, menus rétablis, copie en SVG

1. ✅ **Pourquoi les correctifs de v2026.8.0.8 semblaient inopérants** : rien à corriger dans le code. Le VSIX testé ([drawio-diagrams-editor-2026.8.0.vsix](drawio-diagrams-editor-2026.8.0.vsix)) datait de **13:14**, alors que le correctif du Ctrl+S ([DrawioClient.ts](src/DrawioClient/DrawioClient.ts)) est de **13:41** et celui du collage SVG ([webview-content.html](src/DrawioClient/webview-content.html)) de **14:08** : l'artefact installé était antérieur aux deux. Le `dist/` local, lui, était à jour. Les deux correctifs ont été revérifiés ligne à ligne dans Draw.io v31.3.2 (`EditorUi.js:24831` recopie bien l'action `load` dans `msg.message` de l'événement `autosave` ; `Editor.enableNativeClipboard` est relu à chaque appel, jamais capturé à l'installation des gestionnaires). **VSIX reconstruit dans ce lot** — c'est lui qu'il faut installer pour tester.
2. ✅ **Numéro de version dans la barre de menus**, aligné à droite (nouveau greffon [versionLabel.ts](drawio-custom-plugins/src/versionLabel.ts)). La chaîne est calculée par l'extension ([Extension.ts](src/Extension.ts), `versionLabelFor`) et déposée dans la webview : version **publique** seule en production, version **interne** à quatre segments hors production, conformément à la règle des deux numéros.
3. ✅ **Menu Fichier : « Enregistrer sous… »** ([menu-entries.ts](drawio-custom-plugins/src/menu-entries.ts)) → commande VS Code `workbench.action.files.saveAs` : c'est VS Code qui possède le document, la boîte de Draw.io ne saurait pas où écrire.
4. ✅ **Menu Fichier : « Exporter en tant que »** rétabli — `exportAs` retiré de la liste noire de `Menus.addSubmenu` dans [webview-content.html](src/DrawioClient/webview-content.html). `importFrom` reste masqué, l'entrée « Importer… » de l'extension le remplace.
5. ✅ **Les exports fonctionnent enfin** (nouveau greffon [localFileSave.ts](drawio-custom-plugins/src/localFileSave.ts)) : Draw.io téléchargeait via un `<a download>` sur une URL blob, après avoir affiché sa propre boîte « Enregistrer » aux destinations inexistantes en webview. `saveLocalFile` et `doSaveLocalFile` sont détournés vers l'extension, qui ouvre la boîte native de VS Code et écrit le fichier ([DrawioEditorService.ts](src/DrawioEditorService.ts), événement `saveLocalFile`). Vaut pour tout le sous-menu `exportAs` (PNG, JPEG, SVG, PDF, HTML, XML, JSON…) et pour les bibliothèques.
6. ✅ **Menu Fichier : « Nouvelle bibliothèque… »** — action directe vers `showLibraryDialog(…, App.MODE_DEVICE)` plutôt que le sous-menu amont, qui ne liste hors ligne que des services en ligne indisponibles (Drive, OneDrive, GitHub, GitLab, Trello) séparés par des traits vides.
7. ✅ **Menu Supplément : « Thème… »** — appelle le sélecteur de l'extension (`changeTheme`), pas celui de Draw.io : le thème doit être écrit dans les réglages VS Code, sinon il est perdu au rechargement de la webview (le paramètre `ui` de l'iframe le réimpose).
8. ✅ **Copier une sélection produit du SVG** (nouveau greffon [copySelectionAsSvg.ts](drawio-custom-plugins/src/copySelectionAsSvg.ts)) : l'action `copy` (menu Édition et clic droit) et l'événement `copy` du navigateur (Ctrl+C) passent par `EditorUi.copySvg`. Le presse-papiers reçoit `text/html` avec le SVG en `data:` (ce que lisent Word, PowerPoint, Outlook), la saveur `image/svg+xml`, et l'attribut `content` du SVG qui porte le XML des cellules — un rappel dans Draw.io reste donc éditable. Le Ctrl+C natif est annulé en phase de capture, sinon son comportement par défaut écrasait le presse-papiers avec le seul XML ; le presse-papiers **interne** de Draw.io continue d'être alimenté, le collage local garde ses décalages.
9. ℹ️ Détournement du Ctrl+C limité au champ caché `EditorUi.clipboardElt` : une copie de texte faite dans une boîte de dialogue ou une étiquette en cours d'édition n'est jamais interceptée.
10. ✅ Build extension + greffons (webpack production) et `tsc --noEmit` : 0 erreur hors `node_modules`.
11. ⏳ Chaîne « Export » (libellé du bouton de la boîte d'enregistrement) laissée en langue de base — traduction au lot d'avant publication.

# v2026.8.0.8 — enregistrement en un seul Ctrl+S, coller un SVG, menus expliqués

1. ✅ **Cause du double Ctrl+S trouvée** ([DrawioClient.ts](src/DrawioClient/DrawioClient.ts)) : Draw.io recopie l'action d'origine dans le champ `message` de ses événements — et pas seulement sur les réponses. L'événement `autosave` y recopie l'action `load`, qui n'a pas d'`actionId`. Le `if ("message" in evt) … else if (evt.event === "autosave")` partait donc systématiquement dans la branche « réponse à une requête », n'y trouvait aucun `actionId`, et **avalait l'événement**. Aucune modification du diagramme ne remontait au document : l'onglet restait « enregistré ». Le premier Ctrl+S envoyait un `save` dont le XML différait enfin de l'état connu, ce qui déclenchait l'édition (onglet en non enregistré) ; seul le second Ctrl+S enregistrait vraiment.
2. ✅ Correctif : la branche « réponse » n'est prise que si un `actionId` **correspond à une requête en attente** ; sinon l'événement est distribué par son nom. `autosave` repasse donc par `onChange` → `WorkspaceEdit` : l'onglet devient modifié à chaque geste, et Ctrl+S enregistre du premier coup.
3. ✅ **Cause du « coller un SVG ne marche pas » trouvée** ([webview-content.html](src/DrawioClient/webview-content.html)) : Chromium n'expose pas la saveur `image/svg+xml` sur l'événement `paste` (liste blanche : `text/plain`, `text/html`, `text/uri-list`, `image/png`, `Files`). Draw.io la relit donc via `navigator.clipboard.read()` dans `installImagePasteHandler` — mais seulement si `Editor.enableNativeClipboard`, dont la définition amont est `window == window.top && …`. Une webview VS Code est **toujours** dans une iframe : le drapeau valait faux, la lecture n'avait jamais lieu, le collage ne produisait rien.
4. ✅ Correctif : `Editor.enableNativeClipboard` redéfini dans la webview sur la seule disponibilité de l'API (`navigator.clipboard.read`). L'iframe de webview reçoit bien `allow="… clipboard-read; clipboard-write"`. Si la lecture est refusée malgré tout, chaque appelant retombe sur le presse-papiers interne (`fallback()` / `pasteFromLocalClipboard`) — aucun chemin sans filet.
5. ℹ️ Effet de bord voulu : `Copier comme image` / `Copier comme PNG`, masqués par ce même drapeau dans `Menus.js`, réapparaissent, et Ctrl+C place enfin le XML des cellules dans le presse-papiers système.
6. ℹ️ **Pourquoi les menus sont plus fournis en ligne** : le réglage `offline` (défaut `true`) choisit deux rendus très différents dans [DrawioClientFactory.ts](src/DrawioClient/DrawioClientFactory.ts). En **hors ligne**, la webview sert [webview-content.html](src/DrawioClient/webview-content.html), qui rejoue `App.main()` après avoir patché Draw.io : `addSubmenu` refuse `exportAs` et `importFrom`, `addMenuItem` refuse `print`, `saveAndExit`, `plugins`, `exit`, `defaultMenuItems` perd `help`, et `Menus.put` neutralise `language` et `help`. En **ligne**, l'extension se contente d'une `<iframe src="https://embed.diagrams.net/?embed=1&…">` : code d'une autre origine, **impossible à patcher**, donc tous ces menus restent. La différence ne vient pas de Draw.io mais de l'endroit d'où il est chargé. Les retraits étaient délibérés (téléchargements bloqués en webview, impression sans objet, langue pilotée par le réglage de l'extension) — d'où l'item 1 de « À faire ».
7. ✅ [examples/test.txt](examples/test.txt) supprimé (fichier vide, arbitrage de Frank).
8. ℹ️ Correctifs établis par lecture du code de Draw.io v31.3.2 (`EditorUi.installMessageHandler`, `Editor.enableNativeClipboard`) et validés par `tsc --noEmit` + les deux builds webpack. Le banc d'essai headless monté pour les rejouer hors VS Code n'a pas abouti (Draw.io fige le rendu d'Edge headless après `configure`) et n'a pas été conservé → **vérification manuelle à faire**, item 2 de « À faire ».

# v2026.8.0.7 — mise à jour du sous-module Draw.io v30.0.1 → v31.3.2

1. ✅ Sous-module [drawio](drawio) passé de **v30.0.1** à **v31.3.2** (589 fichiers du webapp modifiés). Aucun patch local à reporter : le sous-module était propre.
2. ✅ API patchées par la webview vérifiées une à une dans le nouvel `app.min.js` (`Menus.addSubmenu` / `addMenuItem` / `put` / `defaultMenuItems`, `EditorUi.init` / `addEmbedButtons` / `createFileData`, `Graph.getSvg`, `mxUtils.getXml`) : toutes toujours présentes, aucun patch à réécrire.
3. ✅ **PlantUML préchargé** dans [webview-content.html](src/DrawioClient/webview-content.html) : depuis v31, `bootstrap.js` charge `js/plantuml/drawio-plantuml.min.js` avant `PostConfig.js` en production, et `PLANT_URL` a disparu de `PreConfig.js` — le rendu PlantUML est désormais **local**, plus de serveur distant. La webview a sa propre séquence de `<script>`, il fallait l'aligner.
4. ✅ [.vscodeignore](.vscodeignore) : `js/plantuml/**` ajouté à la whitelist (+348 Ko). Vérification faite module par module de ce qui est désormais **inliné dans `extensions.min.js`** (ELK 895 Ko, Mermaid 683 Ko, libavoid 559 Ko) et n'a donc pas besoin d'être embarqué séparément ; `js/elk/` et `js/libavoid-js/` restés exclus à ce titre.
5. ✅ Tous les chemins whitelistés revalidés sur la nouvelle arborescence (`js/shapes-14-6-5.min.js`, `styles/`, `stencils/`, `math4/`, `resources/`, `mxgraph/css`+`images`, `plugins/`…) : rien de renommé ni de disparu.
6. ✅ Build vérifié : `build-extension` et `build-plugins` (webpack production) OK, `tsc --noEmit` → **0 erreur** hors `node_modules` (les erreurs `@types/mithril` sont préexistantes, lib DOM absente du tsconfig).
7. ✅ [README.md](README.md) : ligne « Updated to Draw.io v30.0.1 » remplacée par v31.3.2 (auto-routage libavoid, layouts ELK intégrés, PlantUML hors ligne).
8. ℹ️ [CHANGELOG.md](CHANGELOG.md) : trois lignes de notes collées par erreur dans la section `[2026.8.0]` (mise à jour drawio, bug Ctrl+S, coller SVG) retirées — elles étaient déjà dans la liste « À faire » ci-dessus.

# v2026.8.0.6 — préparation de la publication 2026.8.0

1. ✅ Traductions passées en revue avant publication (lot unique, comme prévu) :
    1. ✅ `package.nls.json` / `package.nls.fr.json` : les 65 clés `%…%` du manifeste sont déclarées et traduites, aucune clé morte.
    2. ✅ [l10n/bundle.l10n.fr.json](l10n/bundle.l10n.fr.json) aligné 1:1 sur le code (36 chaînes) : ajout de « New diagram » → « Nouveau diagramme » (nom de l'onglet sans titre, item ⏳ de v2026.8.0.4), retrait de 4 clés mortes depuis la réécriture de la barre d'activité (`Create`, `Diagrams`, `Cannot create or open file "{0}"!`, `Launch Draw.io`).
    3. ✅ Dialogue « Propriétés d'exportation » du plugin webview ([propertiesDialog.ts](drawio-custom-plugins/src/propertiesDialog.ts)) : les deux derniers libellés figés en anglais (« Export Properties », « Disable SVG 1.1 warning ») passent par un mini-dictionnaire indexé sur `mxLanguage`, avec repli anglais. Le reste du dialogue utilisait déjà `mxResources`.
2. ✅ [CHANGELOG.md](CHANGELOG.md) : section `[2026.8.0] - 2026-08-23` (Added / Fixed / Changed) résumant les lots 2026.7.1.1 → 2026.8.0.5, plus le lien de release.
3. ✅ [README.md](README.md) (langue de base) : commandes « New/Open Draw.io Diagram » et « Associate .drawio Files » ajoutées au tableau, nouvelle section « Windows Explorer association », rubrique « What changed in this fork » actualisée.
4. ✅ Build extension + plugins vérifié (webpack production, exit 0) ; `tsc --noEmit` sans erreur dans `src/` et `drawio-custom-plugins/src/`.
5. ⏳ Publication elle-même (`vsce publish`) : en attente de l'accord explicite de Frank.

# v2026.8.0.5

1. ✅ **Cause des « trois clics » trouvée** : le garde-fou anti-démarrage de [ActivityBarFeature.ts](src/features/ActivityBarFeature.ts) reposait sur l'âge du processus hôte (≥ 3 s) ; un clic sur l'icône dans les trois secondes suivant le lancement de VS Code était donc avalé. Remplacé par une seule fenêtre de **400 ms mesurée depuis la création de la vue** : l'extension s'active sur `onStartupFinished`, la restauration du volet suit de quelques millisecondes, un clic humain arrive toujours après.
2. ✅ Barre latérale refermée **avant** l'ouverture du diagramme (au lieu d'après) : plus de volet vide qui apparaît le temps du chargement.

# v2026.8.0.4

1. ✅ Clic sur l'icône de la barre d'activité : ouvre DIRECTEMENT un onglet Draw.io plein format, referme la barre latérale, aucune boîte de dialogue ([ActivityBarFeature.ts](src/features/ActivityBarFeature.ts) réécrite sur le modèle Kablix — `createTreeView` vide + `onDidChangeVisibility`). Le volet n'affiche plus d'entrée « Drawio » ; `"visibility": "collapsed"` retiré de [package.json](package.json) (un volet replié ne déclenche jamais l'événement de visibilité).
2. ✅ Anti-réouverture au démarrage : double garde-fou (âge du processus hôte ≥ 3 s **et** ≥ 1,5 s après l'activation), et plus de rattrapage « déjà visible » — sinon une barre latérale restaurée sur Draw.io ouvrait un diagramme à chaque lancement.
3. ✅ « Nouveau diagramme » n'écrit plus de fichier et n'affiche plus « Enregistrer sous » : le document est **sans titre** (`untitled:Nouveau diagramme.drawio`), créé via `openTextDocument` puis `vscode.openWith` ([diagramTabs.ts](src/utils/diagramTabs.ts)). L'emplacement n'est demandé qu'au premier Ctrl+S ([DrawioEditorProviderText.ts](src/DrawioEditorProviderText.ts) : `saveAs` natif si le document est sans titre).
4. ✅ Re-clic sur l'icône : révèle le diagramme déjà ouvert au lieu d'empiler des onglets vierges (repérage par les groupes d'onglets, `TabInputCustom`).
5. ✅ Dossier courant ([workingFolder.ts](src/utils/workingFolder.ts)) : le dossier du dernier diagramme ouvert ou enregistré devient le dossier proposé par « Ouvrir » et « Enregistrer sous ». Mis à jour par un écouteur `tabGroups.onDidChangeTabs`, donc valable aussi pour un fichier ouvert depuis l'Explorateur Windows.
6. ✅ **Cause de l'ouverture « en mode texte » trouvée** : [.vscode/settings.json](.vscode/settings.json) du dépôt forçait `"workbench.editorAssociations": { "*.drawio": "default", "*.dio": "default", "*.svg": "default" }` (héritage du dépôt hediet). Entrées supprimées.
7. ✅ Réglages globaux de VS Code corrigés : `files.associations` `"*.drawio": "xml"` supprimé (héritage hediet) ; `workbench.editorAssociations` complété par `*.drawio.svg`/`*.dio.svg` → éditeur texte Draw.io et `*.drawio.png`/`*.dio.png` → éditeur binaire, sans quoi les règles existantes `*.svg`/`*.png` → aperçu d'image les ouvraient en image.
8. ✅ **Cause de l'icône absente dans l'Explorateur trouvée** : Windows gardait `Explorer\FileExts\.drawio\UserChoice = Applications\Maxthon.exe`, qui l'emporte sur le ProgId. [FileAssociationFeature.ts](src/features/FileAssociationFeature.ts) efface désormais `UserChoice`/`UserChoiceLatest` (Windows interdit de les écrire, pas de les effacer), déclare `OpenWithProgids` et notifie le shell par `SHChangeNotify` en plus de `ie4uinit`.
9. ✅ Icône `.ico` copiée à un emplacement **stable** (`%LOCALAPPDATA%\drawio-diagrams-editor\drawio.ico`) : le registre ne pointe plus dans le dossier d'installation, qui change à chaque mise à jour et laissait un ProgId sans icône.
10. ✅ Registre de la machine réparé dans la foulée (UserChoice Maxthon effacé, icône recopiée) — l'Explorateur affiche l'icône Draw.io sans attendre la prochaine publication.
11. ✅ Traduction FR de la chaîne « New diagram » (nom de l'onglet sans titre) — faite dans le lot de traductions v2026.8.0.6.

# v2026.8.0.2

1. ✅ Version publique passée au calver du mois : **2026.8.0** (prochaine publication), build interne `2026.8.0.2`.
2. ✅ Entrée « Ouvrir… » ajoutée au menu Fichier de la webview ([menu-entries.ts](drawio-custom-plugins/src/menu-entries.ts)) : c'est un plugin Draw.io, donc il survit à chaque mise à jour du dépôt drawio. L'action envoie `invokeCommand: "open"` → [DrawioEditorService.ts](src/DrawioEditorService.ts) déclenche la commande VS Code `openDiagram` (boîte de dialogue native + bon éditeur personnalisé).
3. ✅ Volet Draw.io masqué au démarrage (`"visibility": "collapsed"` dans [package.json](package.json)) et réduit à une seule entrée « Drawio » qui lance l'éditeur ([ActivityBarFeature.ts](src/features/ActivityBarFeature.ts) : `TreeDataProvider` avec l'icône `media/drawio-icon.svg`). Le bloc `viewsWelcome` a été supprimé.
4. ✅ Toutes les chaînes visibles migrées vers l'API `vscode.l10n` (39 chaînes dans 10 fichiers de `src/`), base en anglais + bundle FR [l10n/bundle.l10n.fr.json](l10n/bundle.l10n.fr.json). `"l10n": "./l10n"` déclaré dans le manifeste ; `engines.vscode` et `@types/vscode` passés à **1.73** (version minimale de l'API `l10n`).
5. ✅ Libellés du menu Fichier de la webview tirés du dictionnaire de Draw.io (`mxResources.get("open"/"import"/"export"/"save")`) : ils suivent désormais la langue de l'éditeur au lieu d'être figés en anglais.
6. ✅ `package.nls.fr.json` complété : plus aucune clé manquante (`displayName`, `description`, `commands.associateFileType.title`).

# v2026.7.1.1

1. ✅ Historique et mémoire récupérés après le déplacement du dossier (`H:/OneDrive/…/drawio-in-vscode` → `c:/- VS Code/Extensions/drawio-diagrams-editor`) : mémoire copiée dans le dossier projet Claude actuel. ℹ️ Aucun transcript de session n'a survécu à l'ancienne purge à 30 jours ; `cleanupPeriodDays` est désormais à **365** dans `~/.claude/settings.json`.
2. ✅ Bug « Ouvrir un diagramme » corrigé ([Extension.ts](src/Extension.ts)) : la commande ajoutait le dossier parent au workspace quand le fichier était en dehors (redémarrage de l'hôte d'extensions → erreur), puis ouvrait avec `vscode.open` — donc l'éditeur texte si `workbench.editorAssociations` vaut `default`. Elle ouvre maintenant directement avec le bon viewType (`…-text` ou binaire pour `.drawio.png`), avec repli sur `vscode.open`.
3. ✅ Association de fichiers Windows proposée à l'utilisateur ([FileAssociationFeature.ts](src/features/FileAssociationFeature.ts)) :
    1. ✅ Proposition unique au démarrage (Oui / Plus tard / Ne plus demander), 15 s après l'activation ; `activationEvents` passe à `onStartupFinished` pour que la question arrive à l'installation comme à la mise à jour.
    2. ✅ Écriture dans `HKEY_CURRENT_USER\Software\Classes` via un `.reg` temporaire (UTF-16 LE + BOM) importé par `reg.exe` — aucun privilège administrateur.
    3. ✅ ProgId `ElectropolFr.DrawioDiagram` : icône `media/drawio.ico`, commande `"Code.exe" "%1"`, extensions `.drawio` et `.dio`.
    4. ✅ Chemin d'installation re-vérifié à chaque démarrage et corrigé en silence (il change à chaque mise à jour de l'extension).
    5. ✅ Commande manuelle « Associate .drawio Files With VS Code (Windows) », masquée de la palette hors Windows.
    6. ✅ Traduction FR des nouvelles clés nls (faite dans le lot v2026.8.0.2).
4. ✅ Fichiers supprimables déplacés dans `A Examiner/` (arborescence d'origine conservée, rien de supprimé) : [debug.log](A%20Examiner/debug.log), [NOTES.md](A%20Examiner/NOTES.md), [README original.md](A%20Examiner/README%20original.md), [tslint.json](A%20Examiner/tslint.json), [examples/temp/](A%20Examiner/examples/temp/). `A Examiner/**` et `Archives/**` exclus du VSIX dans [.vscodeignore](.vscodeignore) mais versionnés dans git.
5. ✅ `tslint` retiré des `devDependencies` (lint mort : le script `lint` n'est qu'un `echo`).

# v2026.7.1

1. ✅ Audit complet du code — 7 bugs corrigés :
    1. ✅ Clé de contexte `experimentalFeaturesEnabled` erronée (`vscode-drawio.…` → `electropol-fr.drawio-diagrams-editor.…`) : la commande « Modifier le diagramme en texte » ne pouvait jamais s'activer ([Config.ts](src/Config.ts)).
    2. ✅ Réglage `enableExperimentalFeatures` lu par le code mais jamais déclaré dans package.json → ajouté + nls en/fr.
    3. ✅ `VsCodeSetting.set()` : `else` manquant → un réglage de dossier de workspace était écrasé au niveau Global ([VsCodeSetting.ts](src/vscode-utils/VsCodeSetting.ts)).
    4. ✅ Listener `onDidChangeTextDocument` jamais disposé à la fermeture d'un diagramme (fuite + merges vers webview morte) ([DrawioEditorProviderText.ts](src/DrawioEditorProviderText.ts)).
    5. ✅ StatusBar « Code Link » jamais disposée ([CodeLinkFeature.ts](src/features/CodeLinkFeature.ts)).
    6. ✅ QuickPick de thème : crash possible sur un séparateur (`onSelect` non gardé) ([DrawioEditorService.ts](src/DrawioEditorService.ts)).
    7. ✅ « Edit Diagram As Text » : `\n` manquant entre sommets mis à jour et nouveaux ([EditDiagramAsTextFeature.ts](src/features/EditDiagramAsTextFeature.ts)).
2. ✅ `.vscodeignore` réécrit : VSIX 57 Mo → **28,5 Mo**. Webapp drawio réduit au runtime réellement chargé (exclus : js/diagramly, js/grapheditor, mxgraph/src, shapes/, integrate.min.js, viewer\*.min.js, WEB-INF, templates, SDK onedrive/dropbox, service-worker/workbox, cartes .map, sources dev). Images du README non embarquées (réécrites en URLs GitHub par vsce). debug.log et « README original.md » exclus.
3. ✅ CHANGELOG 2026.7.1 + bump version + build extension/plugins + vsix empaqueté et installé localement.
4. ℹ️ Fichiers supprimables (RIEN n'a été supprimé) :
    1. [debug.log](debug.log) — bruit crashpad Electron.
    2. drawio-diagrams-editor-2026.5.1.vsix et 2026.7.0.vsix — anciens artefacts (61 Mo).
    3. [README original.md](README%20original.md) — copie de l'ancien README hediet.
    4. [NOTES.md](NOTES.md) — notes de dev upstream.
    5. [examples/temp/](examples/temp/) — fichiers d'essai temporaires.
    6. [tslint.json](tslint.json) — TSLint mort (aucun lint branché).
