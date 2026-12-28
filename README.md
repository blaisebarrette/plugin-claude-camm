# Plugin CAMM pour Claude Code

Installe d'un coup :

- **le connecteur** au configurateur CAMM (aucun compte ni mot de passe) ;
- **le skill `camm-architecte`**, qui conçoit et meuble la mini-maison.

## Installation

Dans Claude Code :

```
/plugin marketplace add blaisebarrette/plugin-claude-camm
/plugin install camm@camm-construction
```

Ouvre ensuite une nouvelle session.

## Utilisation

1. Ouvre ton projet dans le [configurateur](https://cammconstruction.ca/configurateur/)
   et clique « Travailler avec un assistant » pour obtenir un code `CAMM-XXXXX-XXXXX`.
   Le bouton n'apparaît que si CAMM a ouvert cette fonction à ton compte.
2. Dans Claude Code, écris par exemple :
   « Aménage ma mini-maison pour deux personnes, code CAMM-XXXXX-XXXXX ».

Le code donne accès à ton projet pendant la session : ne le remets qu'à ton propre
assistant et ne le publie pas (capture d'écran, forum, courriel).

Selon tes réglages de permissions, Claude Code demande ou non une autorisation avant
d'utiliser les outils CAMM, qui peuvent modifier le projet. Ton projet de travail est
transmis à Claude et à son fournisseur, Anthropic, possiblement hors du Québec.

## Portée

Le plugin est prévu pour Claude Code. Dans le chat claude.ai et dans Cowork, avec un
forfait Team ou Enterprise, un propriétaire de l'organisation doit ajouter le connecteur.
