# Striker Arena ⚽

Jeu de football arcade 11 contre 11, 100 % original (aucune licence : joueurs, clubs et logos fictifs).

## Jouer

Ouvrez simplement `index.html` dans un navigateur (double-clic), ou activez GitHub Pages :

1. `Settings` → `Pages`
2. `Source` : `Deploy from a branch`, branche `main`, dossier `/ (root)`
3. `Save` → le jeu sera disponible sur `https://yoshucode.github.io/machin/`

## Commandes

| Touche | Action |
|---|---|
| ZQSD / WASD / flèches | Se déplacer |
| Maj | Sprint |
| X | Passe (attaque) / Pressing (défense) |
| C | Tir (maintenir pour la puissance) |
| V | Passe en profondeur |
| K | Changer de joueur |
| I | Tacle |
| P | Pause |
| O | Options (pendant la pause) |

Manette (Xbox / PS) : stick pour se déplacer, LT = sprint, A/croix = tir, X/carré = passe, B/rond = tacle, Y/triangle = passe en profondeur, ▭/△ = changer de joueur, Start = pause.

Écran tactile : joystick virtuel à gauche, boutons à droite (pousser le joystick à fond = sprint).

## Options (menu Options, ou touche O en pause)

- **Volumes séparés** : effets sonores et commentateur (0–100 %), activation indépendante du son et de la voix
- **Commentateur vocal** en français (Web Speech API) : coup d'envoi, buts, mi-temps, fin de match
- **Touches remappables** : cliquez sur une action puis appuyez sur la nouvelle touche — les doublons sont refusés
- **Manette** prise en charge automatiquement
- **Mode gaucher** : inverse joystick et boutons sur écran tactile
- **Plein écran** avec verrouillage paysage sur mobile (+ message de rotation en mode portrait)
- **Sauvegarde automatique** de tous les réglages (volumes, touches, équipes, difficulté, durée) dans le navigateur

4 niveaux de difficulté (Facile → Expert), durées de match de 1 à 5 minutes, 6 équipes fictives, IA complète (formations, pressing, gardiens), touches, corners, mi-temps.

## Gameplay

- Joueurs animés : jambes qui courent, indicateur de direction, traînées de vitesse en sprint
- Corps à corps : les joueurs se gênent physiquement
- Dribble dynamique : sprinter pousse le ballon devant soi (plus rapide, plus risqué)
- Tirs calibrés : visée haut/bas pendant la charge, précision affectée par la pression, l'angle et la surcharge
- Tacles engageants : un tacle raté laisse le joueur au sol un instant
- Appels de balle : les attaquants percent vers le but quand l'équipe a le ballon
- Buts : confettis aux couleurs de l'équipe + rugissement de foule
- Commentateur vocal français : coup d'envoi, buts, mi-temps, fin de match

## Historique des versions

| Version | Contenu |
|---|---|
| v5 | Joueurs animés (jambes, direction), traînées de sprint, confettis et foule sur les buts, barre de puissance au-dessus du tireur, sprint et tirs boostés |
| v4 | Badge de version visible sur le menu |
| v3 | Gameplay : corps à corps, knock-on en sprint, tirs réalistes (pression, angles, surcharge), tacles engageants, appels de balle |
| v2 | Rééquilibrage : 3ᵉ joueur au pressing, échelle de difficulté recalibrée (facile festif → expert très dur) |
| v1.5 | Menu Options : volumes séparés + commentateur vocal, touches remappables (doublons refusés), manette, tactile avec mode gaucher, plein écran, sauvegarde automatique, difficulté Expert et match de 5 min |
| v1 | Jeu de base : 11 contre 11, 6 équipes, IA, sons |

Le numéro de version est affiché en bas du menu principal du jeu.
