# Dépôt F-Droid personnel — SafeHabits

Dépôt F-Droid statique de l'application Android **SafeHabits**, généré avec
[fdroidserver](https://gitlab.com/fdroid/fdroidserver) et publié via GitHub Pages.

> **Nécessite Google Play Services** (authentification et synchronisation via Firebase) : ne
> fonctionnera pas sur un appareil entièrement dégooglisé.

## Ajouter ce dépôt dans le client F-Droid

Dans F-Droid → **Paramètres → Dépôts → Ajouter un dépôt** (ou via QR code / lien), renseigner :

- **URL** : `https://xavierlpro-coder.github.io/safehabits-fdroid/repo`
- **Empreinte (fingerprint)** : `67CFA1644E720ACB8968AD0B7F91DD24EF55F1666CB73E1BC26AEF7BE099BF70`

(ou l'URL combinée `https://xavierlpro-coder.github.io/safehabits-fdroid/repo?fingerprint=67CFA1644E720ACB8968AD0B7F91DD24EF55F1666CB73E1BC26AEF7BE099BF70`)

## Mise à jour

**Voie normale.** Pousser un tag `vX.Y.Z` sur le dépôt SafeHabits déclenche
`.github/workflows/release-fdroid.yml` : APK signé, release GitHub, puis mise à jour de **ce** dépôt
(`repo/` et `metadata/`) par une clé de déploiement SSH limitée à lui seul. `CurrentVersionCode` est
réécrit par le workflow : ne pas le modifier à la main.

**Voie de secours.** Copier l'APK dans `repo/` sous le nom `com.safehabits.app_<versionCode>.apk`,
puis lancer `fdroid update` dans un workspace local contenant `config.yml` et `keystore.p12`
(modèle du `config.yml` dans le workflow, étape « Prepare the fdroidserver workspace »).
Ces deux fichiers sont ignorés par git.

## À ne jamais perdre

`keystore.p12` signe l'index de ce dépôt : sa perte empêche de publier une mise à jour crédible du
dépôt. Elle est distincte de la clé de signature de l'application. Sauvegarde hors dépôt.
