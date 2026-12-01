# NeoCode apps — registre des applis

Un seul fichier, [`public/apps.json`](public/apps.json), liste toutes les applis du groupe.
Chaque appli le télécharge de temps en temps (une fois par jour au plus) et propose les **autres** applis de la liste.

- Registre publié : **https://cocosdnc.github.io/neocode-apps/apps.json**
- Page vitrine : https://cocosdnc.github.io/neocode-apps/

Publié automatiquement par GitHub Pages à chaque push sur `main` (≈ 1 minute).
Le fichier est vérifié avant publication (`scripts/validate.mjs`) : si une erreur s'y glisse, rien n'est publié
et les téléphones gardent la dernière version valide.

## Ajouter une appli

1. Mettre son icône (PNG carré, 256×256 conseillé) dans `public/icons/<id>.png`.
2. Ajouter un bloc dans `public/apps.json` (copier celui d'une autre appli) :

| Champ | Rôle |
| --- | --- |
| `id` | identifiant unique, minuscules et tirets (`funnyalarm`). **Chaque appli s'en sert pour se retirer elle-même de la liste : ne jamais le changer.** |
| `name` | nom affiché |
| `active` | `false` pour masquer l'appli sans la supprimer |
| `tagline` / `description` | textes par langue (`fr`, `en`, `es`…). `en` est obligatoire : c'est la langue de secours |
| `icon` | URL de l'icône : `https://cocosdnc.github.io/neocode-apps/icons/<id>.png` |
| `color` | couleur de fond de la carte, `#RRGGBB` |
| `website` | site de l'appli, ouvert quand il n'y a pas de lien store |
| `scheme` | lien profond (`monapp://`) pour ouvrir l'appli si elle est déjà installée |
| `android.storeUrl` / `ios.storeUrl` | lien Play Store / App Store. Laisser `""` tant que l'appli n'y est pas |

3. Ajouter aussi sa carte dans la liste statique de `public/index.html` (lisible sans JavaScript, pour les moteurs de recherche ; le script la remplace ensuite par le contenu de `apps.json`).
4. Commit + push (ou modifier directement le fichier sur github.com, bouton ✏️). C'est tout :
les applis déjà installées verront la nouvelle au prochain rafraîchissement, sans mise à jour.

## APK à télécharger

Chaque appli Android a une Release GitHub dont le tag est son `id` ; l'APK y garde toujours le même lien,
repris dans `android.apkUrl` de `apps.json` et sur la page vitrine (bouton « Télécharger l'APK ») :
`https://github.com/Cocosdnc/neocode-apps/releases/download/<id>/<Nom>.apk`.

Nouvelle version : compiler l'APK release **signé avec la clé habituelle de l'appli** (sinon il ne s'installe
pas par-dessus l'ancien), puis :

```powershell
.\scripts\publier-apk.ps1 -Id sillon -Nom MusicCompletePlayer -Apk ..\Sillon\app\build\outputs\apk\complet\release\app-complet-release.apk -Version 1.1
```

| Appli | Tag | Build | Clé de signature |
| --- | --- | --- | --- |
| ScrollSavior | `scrollsavior` | `ScrollSaver\build.cmd android` → `ScrollSavior.apk`, **puis re-signer** (voir dessous) | `ScrollSaver\keystore\upload-keystore.jks` |
| FunnyAlarm | `funnyalarm` | dossier `Funny Alarm\FunnyAlarm` → `FunnyAlarm-<version>.apk` | celle du projet FunnyAlarm |
| Music Complete Player (Sillon) | `sillon` | `Sillon\build.cmd release` | `Sillon\keystore\` + `keystore.properties` |
| YouMotion | `youmotion` | `YouMotion\build.cmd release` | `YouMotion\keystore\` + `keystore.properties` |

`build.cmd android` signe ScrollSavior avec la clé debug du modèle Expo, publique : ne jamais publier cet APK tel quel.
Le re-signer avec la clé d'envoi (mots de passe dans `ScrollSaver\keystore\upload.properties`) :

```powershell
apksigner sign --ks ..\ScrollSaver\keystore\upload-keystore.jks --ks-key-alias <keyAlias> --out ScrollSavior-site.apk ..\ScrollSaver\ScrollSavior.apk
```

YouMotion n'est pas dans `apps.json` (donc pas proposée dans les autres applis) : elle n'est que sur la page vitrine.

## Vérifier en local

```bash
node scripts/validate.mjs
```

## Brancher une nouvelle appli sur le registre

Donner à Claude, dans le dossier de l'appli, le texte de [`PROMPT_CLAUDE.md`](PROMPT_CLAUDE.md)
en remplaçant `<ID_DE_L_APPLI>` par son `id`.

## Page VPS

[`public/vps.html`](public/vps.html) (https://cocosdnc.github.io/neocode-apps/vps.html) montre le VPS partagé
(`ssh vps`, 146.59.230.206) : projets hébergés, conteneurs, et courbes CPU / mémoire / stockage / swap,
au total et par projet (48 h point par point, 90 jours en moyennes horaires).

Elle lit `https://monitor.146-59-230-206.sslip.io/metrics.json`, écrit toutes les 5 minutes par
[`vps/collect.py`](vps/collect.py) (cron d'`ubuntu`, sans dépendance) et servi par le Caddy de l'hôte
([`vps/monitor.caddy`](vps/monitor.caddy)). Un nouveau projet docker compose apparaît tout seul ; son adresse
est retrouvée dans `/etc/caddy/sites/`.

Installer ou mettre à jour le collecteur : `vps/install.sh` (sans sudo : passe par Docker pour le fichier Caddy).
