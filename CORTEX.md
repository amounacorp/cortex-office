# Cortex Office Desktop

Suite bureautique de bureau de **Cortex Workspace** (Amouna Corp) : traitement de texte, tableur, présentations, PDF,
hors connexion, et documents du Workspace. Copie de [Euro-Office/DesktopEditors](https://github.com/Euro-Office/DesktopEditors),
elle-même basée sur le logiciel ONLYOFFICE d'Ascensio System SIA.

## Changements par rapport à Euro-Office

- Marque : dépôt [amounacorp/cortex-office-brand](https://github.com/amounacorp/cortex-office-brand), placé par la compilation
  dans `build/brands/cortex-office-brand` (icônes, logos, écran de démarrage, installateur Windows).
- `.github/workflows/build.yml` : une seule marque `cortex-office` (non signée, sans mise à jour automatique),
  dépôts lus avec le jeton du dépôt, cache de construction dans `ghcr.io/amounacorp`. Les tâches de publication
  d'Euro-Office et de Nextcloud ne servent qu'aux étiquettes de version : ne pas étiqueter ce dépôt.
- Retirés : `winget.yml`, `update-feeds.yml`, `update-submodules.yml` (propres au projet d'origine), `CODEOWNERS`.

Compilation : Actions → « Build (Windows/Linux/macOS) » → Run workflow. Paquets dans les artefacts
(`windows-packages-cortex-office-x64`, …).

## Licence

AGPLv3 avec les conditions additionnelles d'ONLYOFFICE (voir `LICENSE`) : mentions d'origine conservées, versions modifiées
signalées avec leurs dates (`MODIFICATIONS.txt`, historique git), page « À propos » qui nomme ONLYOFFICE comme développeur
d'origine et donne accès à la licence, aucune marque ni logo ONLYOFFICE utilisés comme marque.

## ⚠ Nom du dépôt

Le dépôt s'appelle `cortex-office` (13 caractères) et non `cortex-office-desktop` : sur les machines Windows de GitHub, le
dossier de compilation répète deux fois ce nom, et certains modèles de documents dépassaient alors la limite de 260 caractères
des chemins Windows (installateur en échec, « The system cannot find the path specified »). Euro-Office (`DesktopEditors`,
14 caractères) est juste sous la limite : ne pas choisir un nom plus long.
