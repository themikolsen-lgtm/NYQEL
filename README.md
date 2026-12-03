# NYQEL

Un générateur d'identités **fictives** pour remplir des formulaires de test, des maquettes ou des bases de données de démonstration.

Chaque identité contient : prénom, nom, genre, date de naissance et âge, adresse, téléphone, e-mail, identifiant, mot de passe, métier, et une identité réseau (pseudo, IPv4, IPv6, adresse MAC, nom d'appareil, navigateur, user-agent).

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
- Les adresses IP viennent des plages réservées à la documentation (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`, `2001:db8::/32`) et les adresses MAC sont marquées « administrées localement ».
