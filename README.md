# Arène de la clairière

Petit jeu d'arène en 3D, jouable dans le navigateur (ordinateur ou téléphone à l'horizontale), de 2 à 4 joueurs en équipes libres :
contre des bots, en ligne entre amis avec un code de salon, ou à plusieurs sur le même écran, avec des manettes ou des téléphones qui servent de manette.
Quatre cartes, choisies à la roulette avant la partie : la clairière, la rivière aux deux bras, le lac gelé et le château.
Quatre modes : le match à mort, capturer la zone, Davids contre Goliath (un joueur tiré au sort devient géant, seul contre tous ; conseillé pour 4 joueurs), et les zombies (seul ou jusqu’à 4, tenir le plus de manches possible ; à plusieurs, on relève ses alliés à terre).

**Jouer** : ouvrir la page GitHub Pages de ce dépôt.

Ce dépôt ne contient que le jeu compilé.

## Jeu en ligne et vie privée

- Connexion **pair à pair** (WebRTC) : la partie passe directement d'un appareil à l'autre, chiffrée.
  Comme pour un appel vidéo direct, les joueurs d'un même salon peuvent connaître l'adresse IP les uns des autres (les invités se relient aussi entre eux) : ne partagez le code qu'avec des personnes de confiance.
- Pour se trouver, les appareils passent par le serveur public de mise en relation de PeerJS (0.peerjs.com) et par un serveur STUN de Google
  (qui sert seulement à connaître sa propre adresse publique). Ils ne voient pas la partie.
- Le code reste valable tant que l'hôte garde son salon ouvert (4 joueurs au plus) ; pendant une partie, un nouveau venu attend et entre à la fin.
- Mode Local : le téléphone manette n'envoie que ses touches, directement à l'ordinateur. Son code à 4 chiffres ne vaut que tant que l'ordinateur est en mode Local.
- Le pseudo choisi est montré aux joueurs du salon : inutile d'y mettre son vrai nom.
- Pas de compte, pas de cookie, pas de mesure d'audience. Le pseudo et les réglages sont gardés seulement dans votre navigateur.
- Pas de serveur relais : sur certains réseaux mobiles, la connexion directe peut échouer (essayer en Wi-Fi).

## Licences

Bibliothèques et modèles 3D : voir [LICENCES-TIERS.txt](LICENCES-TIERS.txt).
