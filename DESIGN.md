# Design — Kickr landing

Source de vérité visuelle : fichier Figma « Kickr », page **DA** (https://www.figma.com/design/dkS3nNAB2jyMJqv0pHV94J/Kickr).
Héritée du thème du pitch « Volt » (`kickr-pitch/src/theme/kickr.scss`) et adaptée au web.

## Principe
Fond presque noir, un seul accent citron vert, Geist. L'accent sert uniquement à l'action (CTA) et aux chiffres, sur moins de 10 % de la page ; une section pleine en citron vert est permise une fois par page (texte en `--k-bg`). Pas d'ombres, pas de dégradés, pas de lueur : la profondeur vient de `surface` et d'une bordure de 1px. Thème sombre uniquement.

## Couleurs (Figma : collections Primitives → Color)
| Token | CSS | Valeur | Usage |
|---|---|---|---|
| bg/base | `--k-bg` | #0B0B0C | Fond de page, texte sur accent |
| bg/surface | `--k-surface` | #131315 | Cartes, champs |
| border/default | `--k-border` | #232326 | Bordures 1px, séparateurs |
| text/muted | `--k-muted` | #8B8B92 | Texte courant, chapôs |
| text/body | `--k-text` | #E8E8EA | Texte fort |
| text/heading | `--k-heading` | #FFFFFF | Titres, `strong` |
| bg/accent, text/accent | `--k-accent` | #C8FF3D | CTA, chiffres, eyebrows, points |
| bg/accent-hover | `--k-accent-hover` | #D9FF7A | Survol du CTA |

## Typographie (styles de texte Figma)
Geist Variable / Geist Mono Variable (`@fontsource-variable/geist`, `/geist-mono`).

| Style | Police | Desktop taille/interligne | Tracking | Mobile |
|---|---|---|---|---|
| Display | Geist 600 | 88/92 | -3.5% | 48/50 |
| Heading/H1 | Geist 600 | 64/68 | -3.5% | 40/44 |
| Heading/H2 | Geist 600 | 48/52 | -3.5% | 32/36 |
| Heading/H3 | Geist 600 | 32/36 | -2.5% | 24/28 |
| Heading/H4 | Geist 600 | 24/30 | -2% | — |
| Body/L | Geist 400 | 20/30 | -0.5% | 18/28 |
| Body/M | Geist 400 | 16/26 | 0 | — |
| Body/S | Geist 400 | 14/21 | 0 | — |
| Label/Button | Geist 500 | 15/20 | -1% | — |
| Label/Eyebrow | Geist Mono 500, MAJUSCULES | 12/16 | +14% | — |
| Label/Pill | Geist Mono 500 | 13/16 | 0 | — |
| Stat | Geist 600 | 120/120 | -5% | 72/72 |
| Code | Geist Mono 400 | 14/22 | 0 | — |

Texte courant en `--k-muted`, mots clés en `strong` blanc 600. Le point de « Kickr. » est en accent.

## Espacements, rayons, layout
- Espacements (base 4) : `--space-1` 4 · 2 8 · 3 12 · 4 16 · 6 24 · 8 32 · 12 48 · 16 64 · 24 96 · 32 128. Dans un bloc : 3 à 8. Entre sections : 24 à 32 (96–128 px), 16 sur mobile.
- Rayons : sm 6 (code inline) · md 10 · lg 14 (blocs de code, nuanciers) · xl 16 (cartes) · full 999 (boutons, pills, champs).
- Layout : conteneur 1200 px, marges 80 px desktop / 20 px mobile, gouttière 24 px, 12 colonnes.

## Éléments
- **Bouton primaire** : fond accent, texte `--k-bg`, Label/Button, padding 12/24, rayon full, hauteur 44. Survol `--k-accent-hover`.
- **Bouton secondaire** : transparent, bordure 1px `--k-border`, texte blanc.
- **Champ** : fond surface, bordure 1px, rayon full, hauteur 44, placeholder muted.
- **Pill** : bordure 1px, rayon full, Label/Pill muted, point de 6px en accent.
- **Eyebrow** : Label/Eyebrow accent au-dessus d'un titre, 12 px d'écart.
- **Carte** : fond surface, bordure 1px, rayon xl, padding 24.
- **Chiffre clé** : Stat en accent, unité en Body/L muted.
- Icônes au trait, blanches, style de `kickr-pitch/slides/icons.tsx`.
