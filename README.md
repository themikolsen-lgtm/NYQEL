# NYQEL — le monde caché

Un générateur d'habitants pour un monde imaginaire, **Nyqel**. Chaque habitant vit dans sa région sur une carte nocturne, et tout le registre est **chiffré**.

## Ce que crée l'app

- une **identité numérique** en lettres et chiffres, par exemple `NYQ-7K4P-92XM`
- un **pseudo**, choisi parmi plusieurs propositions
- une **adresse d'écho** (e-mail) construite à partir du pseudo
- une fiche : prénom et nom inventés, genre, **points de vie**, région, demeure, faction, vocation, sceau secret et une petite légende

## Le monde

Six régions : Brumevale, Îles d'Obsidienne, Hautes-Cendres, Vaux-Lunaires, Marais d'Ombre et Cité de Verre. Six factions : l'Ordre du Voile, les Veilleurs, les Cartographes de Brume, les Marchands d'Écho, les Sans-Nom et la Cour des Runes.

Touche une région pour n'afficher que ses habitants, ou touche un point de la carte pour ouvrir la fiche de l'habitant.

## Points de vie

Les habitants n'ont pas d'âge. 18 ans = 100 PV, puis c'est proportionnel (36 ans = 200 PV, 54 ans = 300 PV).

## Chiffrement

- Au premier lancement, tu choisis une **phrase secrète** (8 caractères minimum).
- Le registre est chiffré dans le navigateur avec AES-GCM 256 bits. La clé est dérivée de la phrase par PBKDF2-SHA-256 (310 000 tours, sel aléatoire), et un vecteur d'initialisation neuf est tiré à chaque sauvegarde.
- La phrase n'est jamais enregistrée. Si tu l'oublies, le registre ne peut pas être récupéré.
- **Verrouiller** efface la clé et les données de la mémoire de la page.
- **Copier le registre chiffré** permet de garder une sauvegarde, illisible sans la phrase.
- Les copies « Tout copier », « JSON » et « CSV » sont en clair, puisque tu les demandes toi-même.

## Utilisation

Ouvre `index.html` dans un navigateur, sur une page en https (GitHub Pages) ou en local. Il n'y a ni serveur ni dépendance. Sur mobile, le bouton « Faire naître un habitant » reste fixé en bas de l'écran.

Les adresses d'écho utilisent le domaine réservé `.example` : elles ne reçoivent aucun message.
