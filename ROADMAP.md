# Feuille de route

État au 1er janvier 2027.

Ce dépôt est un fork d'OpenBoard-org/OpenBoard. Il propose la version stable
amont 1.7.7 avec l'ouverture de la fenêtre principale sur l'écran sous le
curseur et les formes éditables de la PR amont
[#1541](https://github.com/OpenBoard-org/OpenBoard/pull/1541). L'amont
prépare la 1.7.8 (`v1.7.8rc-261127`).

## PR amont

| PR | Branche | Contenu | État |
|---|---|---|---|
| [#1512](https://github.com/OpenBoard-org/OpenBoard/pull/1512) | `feat-main-window-on-active-screen` | écran sous le curseur | ouverte, sans relecture |
| [#1632](https://github.com/OpenBoard-org/OpenBoard/pull/1632) | `fix-wayland-screen-placement` | fenêtres empilées sous Wayland | ouverte, sans relecture |
| [#1545](https://github.com/OpenBoard-org/OpenBoard/pull/1545) | `fix-qt64-colorscheme` | compilation avec Qt 6.4 | fusionnée le 26 octobre |
| [#1548](https://github.com/OpenBoard-org/OpenBoard/pull/1548) | `fix-copy-page-at-end` | copie d'une page en fin de document | fusionnée le 26 octobre |
| [#1549](https://github.com/OpenBoard-org/OpenBoard/pull/1549) | `fix-next-page-id` | compteur d'identifiants de page | fusionnée le 26 octobre |

## À faire

Amont :

- [ ] #1512 et #1632 : essayer le mode bureau, puis X11 ;
- [ ] reporter la seconde des deux qui sera fusionnée, elles sont en conflit
      dans `UBDisplayManager.cpp` ;
- [x] proposer les traductions françaises des formes à l'auteur de la #1541 :
      [letsfindaway#256](https://github.com/letsfindaway/OpenBoard/pull/256) ;
- [x] liste des écrans vidée avec trois moniteurs sous X11 : corrigé dans `dev`,
      confirmé par bruening-bw dans
      [letsfindaway#242](https://github.com/letsfindaway/OpenBoard/issues/242#issuecomment-8283514435),
      le lien avec les réglages de grille reste inexpliqué ;
- [ ] taille de la grille perdue : suivre
      [#905](https://github.com/OpenBoard-org/OpenBoard/issues/905) et les PR
      [#712](https://github.com/OpenBoard-org/OpenBoard/pull/712) et
      [#894](https://github.com/OpenBoard-org/OpenBoard/pull/894) ;
- [ ] compiler la 1.7.8rc, l'utiliser et signaler les défauts ;
- [ ] signaler la palette de style plus large que les 5 couleurs, si le
      défaut se confirme sur `dev`.

Pré-release
[v1.7.7-shapes.2](https://github.com/obook/OpenBoard/releases/tag/v1.7.7-shapes.2) :

- [ ] travailler avec le `.deb` KDE neon sur de vrais documents ;
- [ ] lancer le build Windows : démarrage, formes, textes en français,
      document existant ;
- [ ] transmettre le `.deb` Ubuntu 24.04 au collègue, en précisant que cette
      version ne convertit pas les documents ;
- [ ] ouvrir avec la 1.7.7 officielle un document contenant des formes,
      modifier la page, puis vérifier que les formes ont survécu ;
- [ ] essayer à l'écran le report du 12 octobre : icônes, polygone, relecture
      des formes.

Fork :

- [ ] avancer `master` sur l'amont ;
- [ ] à la sortie de la 1.7.8, reporter `shapes-1.7` dessus (4 fichiers en
      conflit avec la rc) avec la correction de la #1512 ;
- [ ] supprimer les branches fusionnées et `test-shapes`.

À la sortie de la 1.8 : si les PR #1541 et #1512 y sont, le fork n'a plus
rien à ajouter.

## Branches

| Branche | Base | Contenu | Format des documents |
|---|---|---|---|
| `master` | amont 1.7.7 | miroir de l'amont, jamais modifiée | 4.8.0 |
| `projet` | `master` | documents du projet, branche par défaut | 4.8.0 |
| `shapes-1.7` | `master` | écran sous le curseur, formes, traductions, build Windows | 4.8.0 |
| `test-shapes` | `dev` | #1541 avec nos correctifs, sans binaire | 4.9.0 |

Les branches des PR amont partent de `dev` (format 4.9.0).

## Contraintes

- Aucun OpenBoard officiel n'affiche les formes. La 1.7.7 affiche le reste de
  la page et garde les formes dans le fichier tant que la page n'est pas
  réenregistrée.
- Les builds de `dev` convertissent au format 4.9.0 tout document qu'ils
  ouvrent. Seule la 1.7.7 officielle sait le reconvertir. Le projet ne publie
  donc aucun binaire basé sur `dev`.
- Avec trois moniteurs, rebrancher le deuxième peut vider la liste des écrans.
  `dev` et la 1.7.8 attendent 3 secondes avant de relire les écrans, ce qui
  corrige le défaut (vérifié sur `dev` seulement). `shapes-1.7` n'a pas ce
  délai : défaut probable, non vérifié.
- `shapes-1.7` écrit depuis le 12 octobre un format de formes différent de
  celui de `v1.7.7-shapes.2`, incompatible avec les documents antérieurs.

## Report de la #1541 sur la 1.7

La 1.7 demande une palette de couleurs de taille fixe, un aperçu de style sans
quadrillage, le groupe de boutons et le signalement des clics de `dev`, une
palette claire imposée et une palette de style posée contre la barre d'outils.
La #1541 tient en trois commits ; le détail antérieur au 12 octobre est sur la
branche `add-sankore-drawing-tool-unsquashed` de son auteur.

## Publication

- Un push sur `shapes-1.7` construit le zip Windows et les `.deb` Ubuntu 24.04
  et KDE neon (C++20 obligatoire sur neon).
- Un tag `v*` reconstruit les `.deb` avec le numéro du tag.
- Le zip Windows d'une release vient du build de branche du même commit.
