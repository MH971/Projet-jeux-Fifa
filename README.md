# ⚽ FAFA — Football 100 % hors ligne

FAFA est un jeu de football 11 contre 11 inspiré des diffusions TV FIFA, entièrement rendu en **Canvas 2D** (terrain, tribunes, maillots, blasons, ATH) : aucune image, aucune librairie, aucun serveur, aucune connexion requise.

- 3 équipes : **FC Barcelone**, **Paris Saint-Germain**, **Real Madrid** (11 titulaires chacune, avec vitesse / tir / passe / défense qui influencent réellement le jeu)
- Choix de votre équipe et de l'adversaire (match miroir possible, maillot extérieur automatique)
- Match contre l'IA : coup d'envoi, buts, touches, corners, renvois aux 6 m, mi-temps, fin de match
- 3 niveaux d'IA : **Facile**, **Moyen**, **Difficile**
- Stade : bandes de tonte, lignes réglementaires, filets réactifs, panneaux publicitaires, foule animée, projecteurs
- Caméra fluide avec zoom dynamique, physique du ballon (frottement, rebond, lob, poteaux)

## Contrôles

| Action | Touche |
|---|---|
| Déplacement | `Z` `Q` `S` `D` ou flèches |
| Sprint | `Shift` |
| Passe courte | `E` (direction = touches de déplacement) |
| Passe lobée / en profondeur | `R` |
| Tir | `Espace` : maintenir pour charger la jauge, relâcher pour tirer (haut/bas pour viser) |
| Tacle / pressing | `F` |
| Changer de joueur | `X` |
| Pause | `P` |

La flèche cyan indique le coéquipier le mieux placé ; l'anneau jaune, le joueur actif.

## Lancer le jeu hors ligne

Ouvrez simplement `index.html` dans un navigateur récent (Chrome, Edge, Firefox, Safari). Les scripts sont chargés en mode classique (sans modules ES) : aucun serveur local n'est nécessaire.

## Structure

```
index.html        page + menu
css/style.css     style du menu et de la page
js/teams.js       effectifs et statistiques
js/physics.js     ballon, poteaux, filets, détection but / sortie
js/ai.js          niveaux de difficulté et comportement de l'IA
js/renderer.js    stade, joueurs, ballon, ATH
js/game.js        règles, contrôles, boucle de jeu
```

Pour modifier un effectif ou une statistique, éditez `js/teams.js` ; pour régler la difficulté, `F.LEVELS` dans `js/ai.js`.

## Publier sur GitHub / GitHub Pages

```bash
cd FAFA
git init
git add .
git commit -m "FAFA : premier commit"
git branch -M main
git remote add origin https://github.com/<votre-compte>/fafa.git
git push -u origin main
```

Puis sur GitHub : **Settings → Pages → Source : Deploy from a branch → `main` / `(root)`**. Le jeu sera disponible à l'adresse `https://<votre-compte>.github.io/fafa/`.

## Remarque

Projet de fan, non affilié aux clubs cités. Les noms et statistiques sont indicatifs et modifiables.
