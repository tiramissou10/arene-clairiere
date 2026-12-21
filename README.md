# Arène de la clairière

Petit jeu de duel 1v1 en 3D, jouable dans le navigateur (ordinateur ou téléphone à l'horizontale) :
contre un bot, ou en ligne contre un ami avec un code de salon.

**Jouer** : ouvrir la page GitHub Pages de ce dépôt.

Ce dépôt ne contient que le jeu compilé.

## Jeu en ligne et vie privée

- Connexion **pair à pair** (WebRTC) : la partie passe directement d'un appareil à l'autre, chiffrée.
  Comme pour tout appel vidéo, chaque joueur voit l'adresse IP de l'autre : ne partagez le code qu'avec des personnes de confiance.
- Pour se trouver, les deux appareils passent par le serveur public de mise en relation de PeerJS (0.peerjs.com) et par un serveur STUN de Google
  (qui sert seulement à connaître sa propre adresse publique). Ils ne voient pas la partie.
- Le code de salon disparaît du serveur dès que l'adversaire est entré : personne d'autre ne peut rejoindre.
- Pas de compte, pas de cookie, pas de mesure d'audience, aucune donnée enregistrée.
- Pas de serveur relais : sur certains réseaux mobiles, la connexion directe peut échouer (essayer en Wi-Fi).

## Licences

Bibliothèques et modèles 3D : voir [LICENCES-TIERS.txt](LICENCES-TIERS.txt).
