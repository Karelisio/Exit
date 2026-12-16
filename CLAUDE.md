# Exit

## Release

- CI : workflow commun `Karelisio/ci-android`, appelé par `.github/workflows/build.yml` (ne pas renommer ce fichier : `github.run_number` = `versionCode`, lu dans `GITHUB_RUN_NUMBER`).
- Chaque PR qui change l'appli incrémente `VERSION` (X.Y.Z) et ajoute la section `## X.Y.Z` de `CHANGELOG.md` (texte de la release, affiché dans l'appli à la mise à jour).
- À la fusion sur `main`, la release `vX.Y.Z` est publiée avec `Exit-vX.Y.Z.apk` si le tag n'existe pas. L'appli suit `releases/latest` de `Karelisio/Exit` et prend le premier `.apk`.
- Signature : secrets `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD` (même keystore qu'Écho), injectée par la CI. Ne jamais changer de clé : les mises à jour in-app échoueraient.
- Check requis sur `main` : « android / valide ».
- Quand une PR est prête, active toi-même la fusion automatique (gh pr merge --auto --merge) et préviens-moi. Si c'est refusé, dis-le-moi. Exception : demande-moi d'abord si la PR touche aux données enregistrées, à la signature ou à la mise à jour in-app. Avant de l'activer, vérifie que main exige le check android / valide (gh api repos/{owner}/{repo}/rules/branches/main) ; sinon n'utilise pas cette commande et dis-moi que le réglage manque.
