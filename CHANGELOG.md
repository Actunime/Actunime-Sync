# [1.0.0-beta.17](https://github.com/Actunime/Actunime-Sync/compare/v1.0.0-beta.16...v1.0.0-beta.17) (2026-12-25)


### Bug Fixes

* **deps:** correctif domutils et mises à jour mineures ([ca70ce2](https://github.com/Actunime/Actunime-Sync/commit/ca70ce2c61af49fc501766c7649c6a42dbe0ef49))

# [1.0.0-beta.16](https://github.com/Actunime/Actunime-Sync/compare/v1.0.0-beta.15...v1.0.0-beta.16) (2026-12-04)


### Bug Fixes

* **ci:** pnpm/action-setup épinglé par SHA (v6.1.1), lockfile figé, droits d'écriture au niveau du job (SonarCloud) ([00cf93e](https://github.com/Actunime/Actunime-Sync/commit/00cf93e6ce45dffc4df20d2ea6ae7fa628f5458f))
* **background:** précédence explicite dans la regex d'indice de saison (SonarCloud) ([a501d4d](https://github.com/Actunime/Actunime-Sync/commit/a501d4d019e7b611dab3e1f36964078bccd6ed47))
* **background:** promesses ignorées marquées par void (SonarCloud) ([1033fbb](https://github.com/Actunime/Actunime-Sync/commit/1033fbbdc36c3c4f1ecfcf41a342ff8ac62e3994))
* promesses, Number.parseInt/isNaN, replaceAll, fromCodePoint et libellés de formulaire signalés par SonarCloud ([4ea6c00](https://github.com/Actunime/Actunime-Sync/commit/4ea6c0049298b5cea11667f1350d94c165b09bd5))


### Performance Improvements

* regex sans retour arrière super-linéaire, comportement inchangé (SonarCloud) ([b842ab7](https://github.com/Actunime/Actunime-Sync/commit/b842ab74e40cbf4c43d9b47e72689798f976a6ad))

# [1.0.0-beta.15](https://github.com/Actunime/Actunime-Sync/compare/v1.0.0-beta.14...v1.0.0-beta.15) (2026-12-04)


### Bug Fixes

* **strategies:** lit l'épisode dans une liste déroulante « Épisode N » (B123) ([6941c94](https://github.com/Actunime/Actunime-Sync/commit/6941c942dc073ee1541b0965f1be3d8704982541))
* **wizard:** pointe le titre sous un calque et l'option choisie d'une liste déroulante (B123) ([5b34610](https://github.com/Actunime/Actunime-Sync/commit/5b34610b9ebf9b775c1540dd91746ae8f8594ce4))
* **content:** suit le changement d'épisode sans changement d'URL (B123) ([8b1dda7](https://github.com/Actunime/Actunime-Sync/commit/8b1dda7e0c40fb23c8b6f74485dcec715206193a))

# [1.0.0-beta.14](https://github.com/Actunime/Actunime-Sync/compare/v1.0.0-beta.13...v1.0.0-beta.14) (2026-12-04)


### Bug Fixes

* **content:** textes de l'extension tutoyés, comme le site (B122) ([84899d5](https://github.com/Actunime/Actunime-Sync/commit/84899d507a9ee12f900a445c363f688657401ab7))
* **deps:** zod 4.6.7 et cross-spawn 7.1 forcés, audit de sécurité vert (S6) ([084735f](https://github.com/Actunime/Actunime-Sync/commit/084735fb8e72dc5a245f81d77eda3f0a7c99dab5))


### Features

* **popup:** ajout rapide via POST /lists/quick-add, sans pochette ([b90c423](https://github.com/Actunime/Actunime-Sync/commit/b90c42345f4195616541eb8de3183270749f9d1c))

# [1.0.0-beta.13](https://github.com/Actunime/Actunime-Sync/compare/v1.0.0-beta.12...v1.0.0-beta.13) (2026-10-18)


### Bug Fixes

* **sync:** injecte le content script à la demande et affiche l'erreur si l'assistant ne s'ouvre pas ([3f1d6d6](https://github.com/Actunime/Actunime-Sync/commit/3f1d6d6cdf2edbbb0dee42cadad044882d93d9c7))

# [1.0.0-beta.12](https://github.com/Actunime/Actunime-Sync/compare/v1.0.0-beta.11...v1.0.0-beta.12) (2026-10-17)


### Bug Fixes

* **sync:** compare la version du tag à version_name pour la détection de mise à jour ([7d248b6](https://github.com/Actunime/Actunime-Sync/commit/7d248b6185b5cc8d7ab4b14b355fc599cb104739))
* **sync:** connexion exécutée dans le service worker et requêtes API sans cookie ([f1c1d81](https://github.com/Actunime/Actunime-Sync/commit/f1c1d810aa99d3450eb92b8437b47fdf24692ea6))

# [1.0.0-beta.11](https://github.com/Actunime/Actunime-Sync/compare/v1.0.0-beta.10...v1.0.0-beta.11) (2026-10-09)


### Bug Fixes

* **deps:** corrige les vulnérabilités des dépendances (0 haute) ([75f153a](https://github.com/Actunime/Actunime-Sync/commit/75f153abef9306f10fd14a54fd75d2f9221f95bb))

# [1.0.0-beta.10](https://github.com/Actunime/Actunime-Sync/compare/v1.0.0-beta.9...v1.0.0-beta.10) (2026-08-11)


### Bug Fixes

* **security:** renforcer la validation anti-ReDoS des patterns importés ([e1d0d9b](https://github.com/Actunime/Actunime-Sync/commit/e1d0d9b53d5f74fd0d2ec4738048d510947d87a3))

# [1.0.0-beta.9](https://github.com/Actunime/Actunime-Sync/compare/v1.0.0-beta.8...v1.0.0-beta.9) (2026-08-11)


### Bug Fixes

* **overlay:** isoler le champ de recherche des raccourcis clavier du site ([094bb2a](https://github.com/Actunime/Actunime-Sync/commit/094bb2a5a715043bc01e34ddf5e1910f07583e34))

# [1.0.0-beta.8](https://github.com/Actunime/Actunime-Sync/compare/v1.0.0-beta.7...v1.0.0-beta.8) (2026-08-11)


### Bug Fixes

* **detection:** retirer un séparateur résiduel isolé en bout de titre ([7721411](https://github.com/Actunime/Actunime-Sync/commit/772141102275202aa97908805537e48d3be394fa))

# [1.0.0-beta.7](https://github.com/Actunime/Actunime-Sync/compare/v1.0.0-beta.6...v1.0.0-beta.7) (2026-08-11)


### Bug Fixes

* **detection:** accepter le chapitre/épisode 0 comme valeur valide ([41ce785](https://github.com/Actunime/Actunime-Sync/commit/41ce78545bc475be493da2a989beac3863410502))
* **detection:** nettoyer les crochets vides résiduels du titre détecté ([64d4037](https://github.com/Actunime/Actunime-Sync/commit/64d4037d2092a21f9d74325ffeb549de5c768b6f))

# [1.0.0-beta.6](https://github.com/Actunime/Actunime-Sync/compare/v1.0.0-beta.5...v1.0.0-beta.6) (2026-07-15)


### Bug Fixes

* **content:** différer la discovery manga jusqu'à stabilité du titre ([d417b4b](https://github.com/Actunime/Actunime-Sync/commit/d417b4be935af045a9adeefcb9bad1bf46c98e56))
* **overlay:** élisions françaises dans le badge de suivi ([fd08576](https://github.com/Actunime/Actunime-Sync/commit/fd08576bf9588adf8c8c173ab1e9a16739b65dd0))
* **popup:** élisions françaises dans les messages de contribution ([c7f801e](https://github.com/Actunime/Actunime-Sync/commit/c7f801e6241c2954e3bf5628a7b625566d558890))
* **detection:** la stratégie configurée prime sur le numéro extrait de l'URL ([01aaa84](https://github.com/Actunime/Actunime-Sync/commit/01aaa8481e88d4ecefc4009815adfb754644cf13))

# [1.0.0-beta.5](https://github.com/Actunime/Actunime-Sync/compare/v1.0.0-beta.4...v1.0.0-beta.5) (2026-05-05)


### Bug Fixes

* **ci:** bump package.json before build so the zipped manifest.json carries the new version ([79cc7c1](https://github.com/Actunime/Actunime-Sync/commit/79cc7c1d4be10865072a255a0997e37a5d3c6c90))
* **lint:** clear all 13 ESLint warnings ([755841a](https://github.com/Actunime/Actunime-Sync/commit/755841a0b85aba00bfb8bd8430d034068a69f49b))
* **formatlint:** fix code warn ([1291879](https://github.com/Actunime/Actunime-Sync/commit/1291879dc8dea58527df92cfc5ab7b9f1497205d))
* **update-checker:** use /releases?per_page=1 instead of /releases/latest ([5ab1b86](https://github.com/Actunime/Actunime-Sync/commit/5ab1b86e5f5dc0218b79ff11f2cb25c7ad10ab1a))

# [1.0.0-beta.4](https://github.com/Actunime/Actunime-Sync/compare/v1.0.0-beta.3...v1.0.0-beta.4) (2026-05-04)


### Bug Fixes

* **manifest:** convert semver prerelease to Chrome-compatible version ([7181156](https://github.com/Actunime/Actunime-Sync/commit/718115647aed488870025e8ebc4d9ce25146743c))


### Features

* **detection:** add document-title strategy + shared title parser ([408dd3a](https://github.com/Actunime/Actunime-Sync/commit/408dd3aae2984ad2ef9a76bfcf79eb271532ad89))
* **resume:** experimental "Reprendre" button on watching badge ([06406ac](https://github.com/Actunime/Actunime-Sync/commit/06406ac4e189fab72a88e1da0423731900c3d61d))
* **progress:** replace video observer with scroll/page-counter/next-button ([269599f](https://github.com/Actunime/Actunime-Sync/commit/269599f2ee40675ae50b5dd97794e8a5155ee29a))

# [1.0.0-beta.3](https://github.com/Actunime/Actunime-Sync/compare/v1.0.0-beta.2...v1.0.0-beta.3) (2026-05-04)


### Bug Fixes

* **release:** bumper package.json automatiquement via @semantic-release/npm ([4d97bd7](https://github.com/Actunime/Actunime-Sync/commit/4d97bd70bfacb327b0c4af4134273400b211f96a))

# [1.0.0-beta.2](https://github.com/Actunime/Actunime-Sync/compare/v1.0.0-beta.1...v1.0.0-beta.2) (2026-05-03)


### Bug Fixes

* **ci:** ajoute GITHUB_TOKEN au step de génération du .zip ([f3231c9](https://github.com/Actunime/Actunime-Sync/commit/f3231c97c7d0dff62e64771961471423c3100360))

# 1.0.0-beta.1 (2026-05-03)


### Features

* extension v0.1 — tracking, auth and configuration wizard ([4b93dc5](https://github.com/Actunime/Actunime-Sync/commit/4b93dc5ac722f8587e82a17381c64bea6990549d))

# Changelog

Toutes les modifications notables d'Actunime Sync sont documentées ici.

Le format suit [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) et les versions
respectent [SemVer](https://semver.org/lang/fr/).

Les sections de chaque release sont générées automatiquement par
[semantic-release](https://github.com/semantic-release/semantic-release) à partir des
[Conventional Commits](https://www.conventionalcommits.org/fr/v1.0.0/).

<!-- semantic-release injectera les nouvelles entrées au-dessus de cette ligne -->
