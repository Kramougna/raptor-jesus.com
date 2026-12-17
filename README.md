# Raptor Jesus

Mon espace personnel et le hub de mes projets, jeux et expérimentations web.

En ligne : https://raptor-jesus.com

## Apps

- [Print School](https://raptor-jesus.com/print-school/) : fiches de diagnostic et parcours d’impression 3D, avec carnet personnel.
- [Human Dev](https://raptor-jesus.com/human-dev/) : académie frontend, passerelles et préparation aux entretiens ; accès protégé.

- [Fithal](https://fithal.raptor-jesus.com/) : plateforme unique de révision, avec des jeux, des parcours personnels et Munky comme compagnon.
- [Warhammer Survivor](https://warhammer-survivor-tips.raptor-jesus.com/) : guides de progression, builds, évolutions et conseils pour les personnages et les boss.
- [Les petits explorateurs](https://geo.raptor-jesus.com) : jeu éducatif de géographie française.

Chaque app peut disposer de son propre sous-domaine et de son dépôt. Ce dépôt contient uniquement le hub personnel, distinct du site professionnel Ayr.dev.

## Lancement local

Page statique sans dépendance ni étape de compilation.

```sh
python3 -m http.server 5175
```

Ouvrir http://localhost:5175.

## Publication

Publier `index.html` sur un serveur web statique. La version en ligne est servie par Caddy sur le VPS. Les clés et configurations du serveur ne sont pas stockées dans ce dépôt.
