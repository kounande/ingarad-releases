# Ingarad — Mises à jour

Dépôt public servant uniquement à publier les APK d'Ingarad et le `version.json` lu par l'application.

Nouvelle version (ex. 1.1.0) :
1. Incrémenter `version:` dans `pubspec.yaml`, puis `./lancer_projet.sh release`.
2. Créer une Release GitHub (tag `v1.1.0`) avec l'APK renommé `ingarad.apk`.
3. Mettre à jour `version.json` (version, url, notes), commit + push.

Toujours signer avec la même clé (keystore).
