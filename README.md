<p>
  ☕ <strong>Si cette carte vous est utile, vous pouvez soutenir le projet :</strong>
</p>

<div style="white-space: nowrap; line-height: 0;">
  <a
    href="https://www.buymeacoffee.com/Marlboro62"
    target="_blank"
    rel="noopener noreferrer"
    style="display: inline-block; text-decoration: none; vertical-align: middle;"
  ><img
    src="https://img.buymeacoffee.com/button-api/?text=Offrir%20un%20caf%C3%A9&emoji=%E2%98%95&slug=Marlboro62&button_colour=FF5F5F&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00"
    alt="Offrir un café sur Buy Me a Coffee"
    height="45"
    style="display: block; border: 0;"
  ></a>&nbsp;&nbsp;<a
    href="https://ko-fi.com/M4M2QL45X"
    target="_blank"
    rel="noopener noreferrer"
    style="display: inline-block; text-decoration: none; vertical-align: middle;"
  ><img
    src="https://storage.ko-fi.com/cdn/kofi6.png?v=6"
    alt="Soutenir le projet sur Ko-fi"
    height="45"
    style="display: block; border: 0;"
  ></a>
</div>

# Carte OBD2HA

[![Release](https://img.shields.io/github/v/release/Marlboro62/obd2ha-card)](https://github.com/Marlboro62/obd2ha-card/releases)
[![Licence](https://img.shields.io/github/license/Marlboro62/obd2ha-card)](LICENSE)
[![Home Assistant 2024.8+](https://img.shields.io/badge/Home%20Assistant-2024.8%2B-41BDF5.svg)](https://www.home-assistant.io/)
[![CI](https://img.shields.io/github/actions/workflow/status/Marlboro62/obd2ha-card/release.yml?branch=main&label=CI)](https://github.com/Marlboro62/obd2ha-card/actions/workflows/release.yml)

Carte pour Home Assistant qui montre votre voiture en direct : régime, vitesse, températures, batterie,
carburant, pneus et santé du moteur, autour d'un dessin annoté.

Elle utilise les données de l'application Android [OBD2HA](https://github.com/Marlboro62/obd2ha-lite)
et de son intégration, qui doivent être installées. Les capteurs sont trouvés automatiquement.

![Style épuré](images/style-epure.png)

![Style sport](images/style-sport.png)

## Installation

1. Dans Home Assistant, ouvrez **Paramètres > Marketplace** (HACS avant la version 2026.11).
2. Ajoutez le dépôt `https://github.com/Marlboro62/obd2ha-card`, de type **Tableau de bord**.
3. Installez **Carte OBD2HA**, puis rechargez la page.
4. Dans un tableau de bord, ajoutez la carte **OBD2HA**.

La version 2.0 est en bêta : activez les versions bêta de ce dépôt dans le Marketplace pour la recevoir.

Installation manuelle : copiez `obd2ha-card.js` dans `config/www`, puis ajoutez la ressource
`/local/obd2ha-card.js` de type module JavaScript.

## Réglages

Sans réglage, la carte affiche la première voiture trouvée :

```yaml
type: custom:obd2ha-card
```

| Option | Défaut | Rôle |
| --- | --- | --- |
| `voiture` | la première | appareil OBD2HA, ou nom de la voiture dans ses capteurs (`sensor.obd2ha_<voiture>_…`) |
| `nom` | nom de l'appareil | nom affiché |
| `style` | `epure` | `epure` ou `sport` (cadrans gradués) |
| `theme` | `nuit` | `nuit` (bleu nuit) ou `ha` (couleurs du thème de Home Assistant, clair ou sombre) |
| `batterie` | | autre capteur de tension, affiché quand la voiture est hors ligne |
| `capacite` | | capacité du réservoir en litres |
| `pneu_bas` | `2` | pression sous laquelle un pneu passe en orange ; en rouge 0,4 plus bas |
| `max_regime`, `max_vitesse` | `7000`, `240` | fin des cadrans |
| `tuiles` | les 12 premières disponibles | liste des tuiles, dans l'ordre voulu |
| `replie` | `false` | `true` : les détails sont masqués à l'ouverture |
| `capteurs` | | capteur à utiliser pour une mesure, si la carte ne trouve pas le bon |
| `image`, `photo`, `dessin` | | votre propre voiture, voir plus bas |

Tuiles : `liquide`, `huile`, `air`, `cata`, `batterie`, `km`, `carburant`, `charge`, `trajet`, `arret`, `debit`,
`conso`, `avance`, `collecteur`, `volet`, `clim`, `atmo`, `ralenti`, `vidange`, `dtc`.

Seules les mesures que votre voiture envoie s'affichent. La pression des pneus, les ratés par cylindre ou la vidange
viennent de mesures propres à chaque constructeur : beaucoup de voitures ne les donnent pas.

```yaml
type: custom:obd2ha-card
style: sport
nom: Ma voiture
tuiles: [liquide, batterie, carburant, trajet]
capteurs:
  huile: sensor.obd2ha_ma_voiture_temperature_d_huile_moteur
```

Le bouton sous le dessin masque ou affiche les tuiles et la santé du moteur. Le choix est gardé sur chaque appareil.

Si un prénom est réglé dans l'application OBD2HA de chaque téléphone, la carte montre qui est au volant,
puis le dernier conducteur une fois la voiture garée (version complète de l'application).

Un clic sur une valeur ouvre son historique. Le bouton ⋮ affiche tous les capteurs de la voiture.
Hors ligne, les cadrans sont à zéro et les autres valeurs sont les dernières reçues.

## Mettre votre voiture

Déposez une image dans `config/www`, puis indiquez son adresse :

- **un dessin au trait sur fond transparent** (PNG ou WebP) prend les couleurs de la carte ;
- **une photo** demande aussi `photo: true`.

```yaml
type: custom:obd2ha-card
image: /local/ma-voiture.png
```

Les étiquettes s'affichent alors sans trait. Pour les relier à votre image, décrivez les repères dans `dessin`,
dans l'unité de `largeur` et `hauteur` :

```yaml
dessin:
  largeur: 630
  hauteur: 350
  reperes:
    batterie:
      point: [268, 134]        # bout du trait, sur la voiture
      trait: [285, 35]         # départ du trait
      place: [left, 240, 8]    # côté, distance à ce côté, distance au haut
    avg:
      point: [345, 271]
      trait: [325, 316]
      place: [left, 215, 308]
  roues:
    avg: [348, 229, 13, 42]    # centre x, y, demi-largeur, demi-hauteur
```

Repères : `moteur` (liquide et huile ou air), `liquide`, `huile`, `air`, `batterie`, `carburant`, et les pneus `avg`,
`avd`, `arg`, `ard`.
Ajoutez `cache: true` pour un trait pointillé.

## Démonstration

`docs/demo.html` affiche la carte avec une voiture fictive. Ouvrez-la depuis un petit serveur web local.

## Crédits

Le dessin est tiré de la photo
[Moscow, Mazda 3 red, Aug 2025 01](https://commons.wikimedia.org/wiki/File:Moscow,_Mazda_3_red,_Aug_2025_01.jpg)
de Retired electrician, sous [CC0](https://creativecommons.org/publicdomain/zero/1.0/deed.fr). Le logo a été retiré.
Ce projet n'est lié à aucun constructeur automobile.

## Support

Les questions et les problèmes passent par les [issues GitHub](https://github.com/Marlboro62/obd2ha-card/issues).

## Licence

[AGPL-3.0](LICENSE) © 2026 Marlboro62
