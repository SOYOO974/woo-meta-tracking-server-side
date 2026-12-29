---
description: Créer et publier une nouvelle version du plugin sur GitHub (Releases)
---

Ce workflow met à jour les numéros de version, crée un commit, pousse vers GitHub, génère le package d'asset et publie la release officielle.

1. Analyser les derniers commits depuis le précédent tag Git en exécutant la commande :
   ```bash
   git log $(git describe --tags --abbrev=0)..HEAD
   ```
   (ou l'intégralité du log s'il n'y a pas encore de tag), ainsi que les modifications locales en cours.
2. En déduire la **nouvelle version sémantique** (patch, mineur, ou majeur) en fonction de l'importance des changements.
3. Rédiger automatiquement un **changelog** récapitulatif clair et concis.
4. Mettre à jour la ligne `Version: x.x.x` et `define( 'WFBT_VERSION', 'x.x.x' );` dans `woo-fb-tracking-server-side.php`.
5. Mettre à jour `Stable tag: x.x.x` et ajouter les détails de la version générée dans la section `== Changelog ==` du fichier `readme.txt`.
6. **Contrôle de sécurité strict obligatoire (Zéro Info Sensible)** :
   - Vérifier qu'aucune information sensible (jeton Meta `EAAB...`, token GitHub `ghp_...`, mot de passe, clé privée ou URL confidentielle) n'est présente dans les fichiers modifiés ou le code source via `git diff` ou recherche de motifs sensibles.

// turbo
7. Ajouter les fichiers modifiés (`git add woo-fb-tracking-server-side.php readme.txt AGENTS.md .agent/workflows/agent-releaser.md` + tous les fichiers de code modifiés dans `public/`, `includes/`, `languages/` — contrôler avec `git status --short`)

// turbo
8. Créer le commit au format conventionnel (ex. `git commit -m "fix(capi): <résumé> v[VERSION]"`)

// turbo
9. Pousser le commit vers la branche principale (`git push origin main`)

// turbo
10. Créer un tag Git pour la release (`git tag -a v[VERSION] -m "Release v[VERSION]"`)

// turbo
11. Pousser le tag vers GitHub (`git push origin v[VERSION]`)

12. Créer le package zip de release `woo-fb-tracking-server-side.zip` avec Python (standardisation des slashs `/` sous Linux et dossier racine `woo-fb-tracking-server-side`) :
    ```powershell
    python -c "import os, zipfile, pathlib; p = pathlib.Path('.'); ex_d = {'.git', '.github', '.agent', '.agents', '.vscode', '.idea', 'docs', 'tests', 'bin', 'node_modules', '__pycache__'}; ex_f = {'.gitignore', '.gitattributes', '.DS_Store', 'Thumbs.db', 'AGENTS.md', 'CLAUDE.md', 'ROADMAP.md', 'CONTEXT.md', 'PROJECT_CONTEXT.md'}; z = zipfile.ZipFile('woo-fb-tracking-server-side.zip', 'w', zipfile.ZIP_DEFLATED); [z.write(pathlib.Path(r)/f, 'woo-fb-tracking-server-side/' + (pathlib.Path(r)/f).relative_to(p).as_posix()) for r, ds, fs in os.walk(p) if not ds.__setitem__(slice(None), [d for d in ds if d not in ex_d]) for f in fs if f not in ex_f and not f.endswith('.zip')]; z.close()"
    ```
    `as_posix()` évite l'antislash qui casse l'échappement sous le Bash Git. En cas d'échec d'échappement, écrire ce script dans un fichier `.py` du dossier scratch. Vérifier ensuite qu'aucune entrée de l'archive ne contient d'antislash et que `woo-fb-tracking-server-side/woo-fb-tracking-server-side.php` est présent.

13. Publier la release sur GitHub avec l'outil GitHub CLI (`gh`) :
    ```bash
    gh release create v[VERSION] "woo-fb-tracking-server-side.zip" --title "v[VERSION]" --notes-file "<scratch>/release-notes-[VERSION].md"
    ```
    Puis supprimer le zip local temporaire :
    ```powershell
    Remove-Item -Force ".\woo-fb-tracking-server-side.zip" -ErrorAction SilentlyContinue
    ```
