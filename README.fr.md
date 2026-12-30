<p align="center"><a href="https://leiaperch.github.io/neve-arete/"><img src="docs/images/hero.jpg" alt="Page de lancement de la montre Arête, en thème clair" width="100%"></a></p>

<h1 align="center">Névé Arête</h1>

<p align="center">Une page de lancement pour une montre d'alpinisme, où le produit bouge pendant qu'on lit.<br>
<a href="https://leiaperch.github.io/neve-arete/">Démo en ligne</a> · <a href="https://www.altaxia.fr/projets/neve/">Page du projet</a> · <a href="README.md">Read in English</a></p>

NÉVÉ est un horloger fictif qui veut ouvrir les précommandes de l'Arête, une montre qui n'existe encore qu'en fichier 3D. La page la présente sans séance photo : chaque paragraphe a son plan de caméra, et la caméra suit la lecture.

C'est une étude de cas. La marque, le prix et les caractéristiques sont inventés, et le formulaire de commande n'envoie rien.

| | |
|---|---|
| ![Le cadran de près](docs/images/dial.jpg) | ![La lunette gravée](docs/images/bezel.jpg) |
| ![Un nom gravé sur le fond de boîte](docs/images/engraving.jpg) | ![Le coloris rouge](docs/images/colours.jpg) |
| ![Le bracelet vu de l'intérieur](docs/images/strap.jpg) | ![Le thème sombre](docs/images/dark.jpg) |

## À essayer

- Faire défiler pour passer d'un plan à l'autre, dans les deux sens
- Lire sa propre heure sur la montre : les aiguilles suivent l'horloge de l'appareil
- Taper jusqu'à 18 caractères et les voir gravés sur le fond de boîte
- Changer de coloris, parmi quatre, et passer du thème clair au thème sombre

## Fonctionnement

- **Défilement natif.** La page ne prend jamais la main sur le défilement. La position de lecture choisit un plan, et la caméra le rejoint avec un léger amorti. Voir [`story.ts`](src/story.ts).
- **Rendu à la demande.** La scène n'est redessinée que si quelque chose change. Un visiteur qui lit sans bouger coûte une image par seconde, pour la trotteuse. Voir [`stage.ts`](src/stage.ts).
- **Un modèle allégé.** Un script repeint les textures qui portaient des logos, compresse la géométrie et convertit les textures en WebP. Le fichier passe de 7,4 à 2,2 Mo. Voir [`build-model.mjs`](tools/build-model.mjs).
- **Des coloris sans à-coup.** Ce sont des variantes de matériaux du fichier glTF, compilées pendant le chargement.
- **Des mesures en direct.** Le bas de la page affiche le nombre d'images calculées par le navigateur et son temps de repos.

## Lancer le projet

```bash
npm install
npm run dev
```

La page s'ouvre sur http://localhost:5192.

Fait avec three.js, TypeScript, GSAP et Vite.

## Crédits et droits

- Direction artistique, textes et code : Altaxia
- Modèle 3D : « Chronograph Watch » par Eric Chadwick, Darmstadt Graphics Group, tiré des [Khronos glTF Sample Assets](https://github.com/KhronosGroup/glTF-Sample-Assets), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr). Les logos d'origine ont été retirés, le cadran, le fermoir et le fond de boîte repeints.

En dehors du modèle, ce dépôt n'a pas de licence libre. Le code peut être lu et la démo lancée ; pour réutiliser quelque chose, merci de demander.
