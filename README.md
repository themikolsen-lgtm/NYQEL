# NYQEL — ta vie numérique

Une seconde vie numérique dans des mondes inventés. Chaque compte fait naître **un seul habitant**, qui grandit en accomplissant des missions, en tissant des liens et en voyageant de monde en monde.

## Accueil et compte

- Au départ, **aucun monde n'est ouvert**.
- Pas d'e-mail ni de pseudo pour le compte : il se crée avec **trois secrets**.
  - un **mot de passe** (8 caractères minimum)
  - une **phrase secrète** (12 caractères minimum)
  - une **réponse secrète** (3 caractères minimum ; les majuscules et les espaces autour ne comptent pas)
- Il faut les trois pour se connecter. Ensemble, ils *sont* ton compte et chiffrent tout.
- Un compte = **un habitant**, pour toujours. Il naît à Nyqel, le premier monde.
- Plusieurs comptes peuvent exister sur un même appareil.

## Ton habitant

- une **identité numérique** en lettres et chiffres : `NYQ-XXXX-XXXX`
- un **pseudo**, choisi parmi plusieurs propositions
- une **adresse d'écho** (e-mail) construite à partir du pseudo, sur le domaine réservé `.example`, qui ne reçoit aucun message
- prénom et nom inventés, genre, **points de vie**, région, demeure, faction, vocation, date de naissance, sceau secret et légende

**Points de vie** : il n'y a pas d'âge. 18 ans = 100 PV, puis c'est proportionnel (36 ans = 200 PV).

## Les mondes

| Monde | Ambiance | Pour l'ouvrir |
|---|---|---|
| **Nyqel** | brume et lanternes | ouvert à la naissance |
| **Ozhaïra** | sables de sel | 3 missions réussies |
| **Thyrnelis** | abysses engloutis | 8 missions réussies et 3 liens |
| **Quorvael** | forêt de givre | 15 missions réussies, 6 liens et 500 PV |

Chaque monde a six régions, ses factions, ses vocations et ses propres habitants (des personnages du monde). Une fois un monde ouvert, touche-le pour y faire voyager ton habitant.

Ce sont des noms inventés. Une recherche web n'a trouvé aucun d'eux à l'identique, mais personne ne peut garantir qu'un nom n'existe nulle part.

## La carte

Chaque monde a sa propre carte, toujours la même, mais entièrement imaginaire : un continent aux côtes irrégulières et à l'ombre portée, un océan avec ses bandes de profondeur, un relief ombré avec reflets, des courbes de niveau autour des montagnes, des sommets enneigés, des rivières, une rose des vents et une échelle. Chaque région a son terrain : montagnes, volcans, forêts, marais, dunes, plaines de sel, canyons, lacs, coraux, gouffres ou villes.

## Journal de bord

Un journal secret pour noter tout ce que tu veux. Chaque note est datée, porte le nom du monde où tu étais, et se retrouve avec la recherche. Les notes sont chiffrées avec ton compte : personne d'autre ne peut les lire.

## Missions et liens

- **Missions** : faciles, moyennes ou périlleuses. Une réussite fait gagner des PV, un échec en fait perdre. À 0 PV, ton habitant est épuisé.
- **Liens** avec les habitants d'un monde : allié, rival, famille ou mentor. Chaque allié ou mentor ajoute 5 % de chances aux missions, chaque rival en retire 5 %. Les liens sont tracés sur la carte.

## Chiffrement

- AES-GCM 256 bits. La clé est tirée du mot de passe, de la phrase secrète et de la réponse secrète par PBKDF2-SHA-256 (310 000 tours), avec un vecteur d'initialisation neuf à chaque sauvegarde.
- Rien n'est envoyé sur internet. Les données restent chiffrées dans le navigateur de l'appareil.
- Les trois secrets ne sont jamais enregistrés. **Si l'un d'eux est perdu, l'habitant est perdu.**

## Utilisation

Ouvre `index.html` dans un navigateur, sur une page en https (GitHub Pages) ou en local. Il n'y a ni serveur ni dépendance, et la page s'adapte au mobile.
