# NYQEL

Un générateur d'identités **fictives** pour remplir des formulaires de test, des maquettes ou des bases de données de démonstration.

Chaque identité contient : une **identité numérique** en lettres et chiffres (ex. `K7QM-4XP2-9TAR`), un **pseudo** choisi parmi plusieurs propositions, un **e-mail** construit à partir du pseudo, et une fiche complète (prénom, nom, genre, points de vie, adresse, téléphone, mot de passe, métier).

## Utilisation

Ouvre `index.html` dans un navigateur. Tout fonctionne dans la page, sans serveur ni dépendance.

- **Générer une identité** : bouton bleu, ou la barre d'espace
- Réglages : genre, tranche d'âge, domaine de l'e-mail
- Copier un champ, tout copier, ou copier en JSON
- Génération en lot au format CSV (jusqu'à 500 lignes)

## Données fictives

- Les e-mails utilisent `example.com`, `example.org` ou `example.net`, des domaines réservés aux exemples (RFC 2606). Aucun message n'y est jamais livré.
- Les téléphones sont dans les plages que l'ARCEP réserve à la fiction (`01 99 00 …` et `06 39 98 …`).
- Les mots de passe sont tirés avec `crypto.getRandomValues`.

## Points de vie

Les identités n'ont pas d'âge : elles ont des points de vie. 18 ans = 100 PV, puis c'est proportionnel (36 ans = 200 PV, 54 ans = 300 PV).

## Mobile

La page s'adapte au téléphone, avec un bouton « Générer » toujours visible en bas de l'écran.
