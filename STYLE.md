# Charte du dépôt

Principes : titres courts (six mots maximum), cartes de poids inégal (bento), palette calme avec un seul accent vif, pas de dégradés. L'accent est réservé à ce qu'on veut faire cliquer.

## Palette

| Rôle | Clair | Sombre |
|---|---|---|
| Fond | `#F7F7F5` | `#0E1116` |
| Texte | `#14171A` | `#F2F3F5` |
| Texte secondaire | `#5F6670` | `#A3A9B3` |
| Carte | `#FFFFFF` | `#171B22` |
| Filet | `#E4E5E1` | `#262B34` |
| Accent | `#3B5BFF` | `#7C93FF` |

## Polices

Inter (variable) ou Roboto Flex. Sur un site : `clamp()` et `font-variation-settings`. Sur GitHub : le titre géant vit dans une bannière SVG (`assets/`).

## Conventions markdown

- Un seul `#` par fichier.
- Titres de niveau 2 pour les 6 parties de la leçon.
- Alertes natives : `[!TIP]`, `[!WARNING]`, `[!IMPORTANT]`.
- Réponses du quiz dans `<details>`.
- Nommage : `modules/NN-sujet/lecon.md`.
- En-tête YAML : `module`, `titre`, `duree`, `niveau`, `maj`.
