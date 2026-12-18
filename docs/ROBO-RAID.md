# Robo Raid

[Retour au README](../README.md) · [Guide de développement](DEVELOPPEMENT.md) · [Sprites et Ply2D](../vendor/ply2d/README.md)

Jeu de tir à la première personne en pixel art. Le joueur infiltre une usine de robots néon et monte trois étages jusqu’à l’ascenseur. Les couloirs sont dessinés par lancer de rayons. Les robots, les bonus et l’arme sont des modèles voxel originaux rendus par Ply2D, comme les avions de Sky Bandits. Le jeu s’ouvre avec le fragment [#raid](https://sambel.github.io/crash-club/#raid).

## Jouer

| Action | Clavier et souris | Écran tactile | Manette |
| --- | --- | --- | --- |
| Se déplacer | ZQSD (WASD en QWERTY) ou ↑ ↓ | Pouce gauche : le joystick apparaît sous le doigt | Stick gauche |
| Viser | Souris (pointeur capturé) ou ← → | Glisser sur la moitié droite | Stick droit |
| Tirer | Clic gauche ou Espace, maintenus | Bouton TIR maintenu | Gâchette droite ou A |
| Glisser | Maj | Bouton GLISSER | Gâchette gauche ou B |
| Pause | Échap ou P | Bouton Ⅱ | Start |

Le paysage est recommandé sur téléphone. Au doigt et à la manette, une aide à la visée fait glisser doucement le viseur vers le robot visible le plus proche du centre, plus franchement pendant le tir ; elle reste coupée à la souris. Le premier clic capture la souris sans tirer. Échap la libère et met la partie en pause. Si le navigateur refuse la capture, on vise en glissant avec le bouton enfoncé. À la manette, A ou Start lance la partie et valide les bilans.

## Règles

- **Étages.** La carte d’accès ouvre la porte rayée rouge. L’ascenseur doré termine l’étage. Au troisième étage, la carte est portée par le gardien.
- **Points faibles.** Les parties lumineuses des robots (œil, visière, capteurs, bouches de canon) triplent les dégâts. Le viseur devient doré quand il les couvre. La cible est le sprite réellement visible au centre de l’écran, avec une tolérance de 3 pixels (7 sur écran tactile). Une caisse placée devant un robot le protège.
- **Canon à chauffe.** Chaque tir chauffe l’arme. Entre 60 % et 92 %, la zone dorée de la jauge, les tirs sont brûlants et font le double de dégâts. À 100 %, l’arme surchauffe et se bloque environ 1,3 s. Les cellules du canon passent du cyan au doré puis au rouge.
- **Glissade.** Une poussée rapide qui rend invulnérable un court instant. Frôler un tir ennemi pendant la glissade rapporte 25 points d’esquive.
- **Robots.** Le drone tourne autour du joueur et tire vite. La sentinelle s’arrête, allume son canon puis envoie un tir lent qu’on peut esquiver. La sentinelle chromée de l’étage 2 absorbe les tirs (PING) : seules ses parties lumineuses l’endommagent. Le gardien de l’étage 3 tire en éventail, appelle des drones à mi-vie et accélère quand il est presque détruit.
- **Alarme.** Aux étages 1 et 2, ramasser la carte déclenche l’alarme : des drones sortent des bouches d’aération situées à au moins trois cases du joueur.
- **Armes spéciales.** On les trouve posées dans les étages, dans les caisses ou sur les robots détruits. On les utilise jusqu’à la dernière munition, puis on revient au blaster. Elles ne chauffent pas, tirent même pendant une surchauffe et entament le chrome sans viser ses points faibles. Le nom et les munitions de l’arme en main s’affichent sous la jauge de chaleur. Reprendre la même arme ajoute ses munitions, jusqu’au double.

| Arme | Munitions | Effet |
| --- | --- | --- |
| Canon à confettis | 14 | Neuf plombs en éventail, chacun arrêté par le premier obstacle. Dévastateur de près. |
| Lance-pétards | 8 | Bombe en cloche qui rebondit sur le sol et les murs, puis explose au contact d’un robot, après cinq rebonds ou au bout de 2,4 s. Elle épargne le joueur. |
| Zappeur | 70 | Décharge continue qui rebondit de la cible vers trois robots proches au plus. |

- **Butin.** Chaque robot détruit lâche des boulons dorés (3 pour un drone, jusqu’à 24 pour le gardien). Ils rebondissent puis filent vers le joueur quand il passe à moins de trois cases ; chacun vaut 10 points et le son monte quand on les enchaîne. Une sentinelle lâche parfois une arme, le gardien toujours le zappeur.
- **Caisses.** Elles protègent ce qui est derrière tant qu’elles tiennent (8 points de vie), puis se brisent et livrent une arme, un soin ou une surcharge, avec quelques boulons.
- **Barils rouges.** Ils explosent en chaîne, à 0,12 s d’intervalle, et blessent les robots comme le joueur.
- **Explosions.** Boule de feu en bouffées de couleur, onde de choc au sol, débris aux couleurs de ce qui explose, braises, fumée, secousse, éclair et bref ralenti, proportionnés à la force de l’explosion. Les grosses mêlent une vraie détonation de la banque de sons à la synthèse.
- **Score.** Chaque robot détruit rapporte des points, multipliés par la série (destructions à moins de 2,8 s d’intervalle, jusqu’à ×8) et augmentés de 50 % s’il finit sur un point faible. À la fin d’un étage, trois étoiles récompensent le temps sous l’objectif, une précision d’au moins 55 % et 30 dégâts subis au plus. Chaque étoile vaut 500 points, et chaque seconde gagnée sur l’objectif 10 points.
- **Défaite.** On réessaie l’étage avec le score qu’on avait en y entrant. Le record est conservé dans le navigateur, clé `raidRecord`, à chaque fin d’étage, défaite ou retour au menu.

## Sources

| Fichier | Rôle |
| --- | --- |
| [raid.html](../raid.html) | Modèle : écran titre, HUD, commandes tactiles, pause et bilan. |
| [raid.js](../raid.js) | Moteur : textures, étages (`LEVELS`), lancer de rayons, sprites, IA, armes, sons, entrées. |
| [robots.js](../robots.js) | Modèles voxel (`drone`, `walker`, `guardian`, bonus, boulon, caisse, baril, blaster et armes spéciales en main et au sol), cache de sprites et jaquette du menu. |

### Son

Tout est synthétisé avec WebAudio et ne démarre qu’après un geste du joueur. La musique est un séquenceur chiptune à 132 BPM en la mineur (`sequence()`) : basse pompée, arpège et charleston en exploration ; grosse caisse, claque et mélodie dès qu’un robot chasse le joueur, toujours au début d’une mesure. Le bouton SON coupe la musique et les bruitages.

### Rendu

`render()` lance un rayon par colonne d’un tampon basse résolution, environ 480 × 270 en paysage, puis projette le sol et le plafond pixel par pixel. Les portes coulissent au milieu de leur case. La brume avance par paliers (`BAND`), comme l’éclairage de Ply2D. Les pixels lumineux la traversent presque intacts. Chaque étage a sa propre ambiance dans `MOODS` : couleur de brume et néon d’accent. Les textures sont recalculées au chargement de l’étage.

`drawSprites()` trie robots, bonus, tirs et débris du plus loin au plus proche. Chaque robot est demandé à `Robots.sprite(type, angle, image)` sous l’angle réel qui le sépare du joueur, puis tracé colonne par colonne derrière les murs (`zbuf`). Le même passage note ce qui se trouve sous le viseur et si ce pixel est lumineux : c’est la base du tir au pixel près.

`Robots.sprite()` quantifie l’angle en 16 directions et garde jusqu’à 420 images en cache. `prewarm()` les calcule au début de l’étage pour éviter les saccades. Le paramètre `spread` écarte les tranches de voxels (la vue éclatée de Ply2D) pendant l’explosion d’un robot.

### Ajouter ou modifier un étage

Une carte est une liste de chaînes de même longueur, fermée par des murs.

| Signe | Sens |
| --- | --- |
| `#` `=` `%` `&` `@` `\|` | Murs : panneau, néon, écrans, tuyaux, danger, ascenseur |
| `D` `K` | Porte, porte à carte. Toujours entre deux murs. |
| `E` | Plancher de l’ascenseur, la sortie |
| `P` | Départ, orienté vers la première case libre (est, sud, ouest puis nord) |
| `d` `w` `m` `G` | Drone, sentinelle, sentinelle chromée, gardien |
| `h` `c` `s` | Soin, carte d’accès, surcharge |
| `b` `x` `v` | Baril explosif, caisse cassable, bouche d’aération pour l’alarme |
| `f` `r` `z` | Canon à confettis, lance-pétards, zappeur |

`python3 tests/check.py` vérifie que chaque étage est fermé et que ses portes sont encadrées. Il vérifie aussi que la carte est accessible sans franchir `K`, que l’ascenseur ne l’est qu’à travers `K` et que chaque robot, bonus ou obstacle peut être atteint.

### Modifier un robot

Les fabriques de [robots.js](../robots.js) remplissent un volume voxel avec `fillBox`, `fillSphere` et `fillCylinder`. L’avant est −Y, le haut +Z et le pivot est posé au sol. Le dernier argument `true` rend un voxel lumineux, ce qui en fait aussi un point faible. 50 voxels valent la hauteur d’un mur. Après modification, reconstruire puis regarder le robot de face, de profil et de dos en jeu.

## Vérifier

```sh
python3 build.py
python3 tests/check.py
npm test
```

`tests/arcade.cjs` lance Robo Raid depuis le menu, avance, tire, glisse, met en pause, reprend puis revient à l’arcade. `tests/raid.cjs` joue ensuite des étages d’essai et ne juge que ce que voit le joueur : robot détruit et boulons ramassés, caisse qui protège puis cède, chaque arme spéciale, baril, chaleur et surchauffe, trois étages et record, défaite, manette simulée, tactile à quatre doigts et aide à la visée. Aucune erreur de console n’est tolérée. Pour les sensations, jouer au moins un étage au clavier et à la souris, puis sur un écran tactile en paysage.
