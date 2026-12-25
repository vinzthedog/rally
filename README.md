# Rally

Jeu de rallye en vue arrière, à jouer à la manette, en écran horizontal. Quatre spéciales de 2 à 2,8 km, une par décor, et quatre couleurs de voiture. Aucune image : tout est fabriqué en code.

| Fichier | Rôle |
|---|---|
| `index.html` | La page du jeu |
| `jeu.js` | Tout le jeu : décors, voiture, conduite, manette, son |
| `three.min.js` | Three.js 0.150.1, bibliothèque 3D libre (licence MIT) |

## Les spéciales

| Décor | Spéciale | À franchir |
|---|---|---|
| Savane | Le canyon rouge | bosses, deux gués, passage au fond d'un canyon sous des arches naturelles, grand saut |
| Forêt | La rivière aux bouleaux | deux sauts, deux petits ponts de bois à une voie, un gué |
| Montagne | Le col du Vautour | épingles, deux tunnels, un viaduc, deux ravins sans barrière |
| Neige | Le lac gelé | pont couvert, lac gelé, tunnel, deux sauts |

## Commandes

| Action | Manette | Clavier |
|---|---|---|
| Tourner | Stick gauche | ← → |
| Accélérer | RT / R2 | ↑ |
| Freiner, puis reculer | LT / L2 | ↓ |
| Frein à main | A / croix, ou RB / R1 | Espace |
| Se replacer sur la piste | Y / triangle | R |
| Recommencer | Start / Options | Entrée |

Sur téléphone sans manette : toucher un côté de l'image pour tourner, la voiture accélère seule.

## Jouer sur son ordinateur

Télécharger le dépôt (**Code** → **Download ZIP**), le décompresser, puis ouvrir `index.html` dans Chrome ou Edge.

## Mettre en ligne (GitHub Pages, gratuit)

**Settings** → **Pages** → **Deploy from a branch** → branche **main**, dossier **/ (root)** → **Save**. Le jeu est ensuite à l'adresse `https://vinzthedog.github.io/rally/`.

## Modifier le jeu

Dans `jeu.js` :

- `STG` : les spéciales, chacune une liste de `[longueur en mètres, angle en degrés (positif = gauche), dénivelé en mètres, ouvrage, option]`. Ouvrages : `saut`, `bosses`, `gorge`, `gue`, `pont` (`bois`, `pierre`, `couvert`), `tunnel`, `ravin`, `lac` ;
- `DEC` : les décors et leurs couleurs ;
- `CARS` : les couleurs de voiture ;
- `LOOKS` : la caméra et le rendu de l'image.

## Supermotard

Le dossier `moto/` contient un second jeu : un contre-la-montre en supermotard sur le tracé du circuit Carole. Ouvrir `moto/index.html`.

Tracé : © contributeurs OpenStreetMap, licence ODbL.
